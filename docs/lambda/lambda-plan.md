# Lambda Plan

- **Team:** Team 8
- **Project name:** Khmer Word Spotting
- **Team repository URL:** https://github.com/the-zenith-org/Cloud-Computing-Project
- **Lab session date:** 2026-12-18
- **Members present:** La Vireak | Loeng Pheaktra | Chi Sav Moeng
- **Report written by:** IM Chheangngim

---

## 1. Our app and where Lambda fits

**Khmer Word Spotting** is a full-stack web application where users upload scanned Khmer PDFs and images (`.pdf`, `.jpg`, `.jpeg`, `.png`), choose a trained YOLO word-detection model alongside our CRNN + Khmer lexicon recognizer, and search recognized Khmer Unicode words with exact bounding-box highlighting in an interactive document viewer.

While interactive search queries, page viewing, and heavy PyTorch/YOLO/CRNN ML inference run together on our two EC2 instances (`team8-api-a` and `team8-api-b`) behind `team8-alb` (with document metadata and recognized words stored in `team8-db` on RDS PostgreSQL), lightweight post-upload and post-delete tasks—such as validating and sorting uploaded files, recording optional audit metadata, and cleaning up orphaned rendered page images in S3—are ideal for AWS Lambda so they run automatically in the background without blocking users on the web server.

## 2. Event inventory

| # | When ___ happens (the event) | Event source (service and event type) | Function name | Then ___ (what the function does) | Result goes to | Now / Later |
|---|---|---|---|---|---|---|
| 1 | The API (`team8-api-a` or `team8-api-b`) saves a raw PDF or image document to S3 after receiving a user upload via `team8-alb` | S3 `team8-documents-<Account ID>`, `PUT` (`ObjectCreated:Put`) in `incoming/` | `team8-check-document` | Validates extension (`.pdf`, `.jpg`, `.jpeg`, `.png`) and size (`<= 25 MB`), copies valid files to `validated/` or invalid ones to `rejected/`, and deletes the original from `incoming/` | S3 `team8-documents-<Account ID>` (`validated/` or `rejected/`) and CloudWatch Logs | Now |
| 2 | A validated document is placed into `validated/` | S3 `team8-documents-<Account ID>`, `ObjectCreated:*` in `validated/` | `team8-record-document` | Extracts document key, file type, byte size, and upload timestamp and saves an optional idempotent upload audit record (not needed now because the EC2 API already records document metadata in `team8-db` PostgreSQL) | Optional DynamoDB audit table (or `team8-db` PostgreSQL) and CloudWatch Logs | Later |
| 3 | A document is deleted from `validated/` | S3 `team8-documents-<Account ID>`, `ObjectRemoved:Delete` in `validated/` | `team8-clean-pages` | Deletes all associated rendered page images under `pages/<document-stem>_page_*.png` so no orphaned page renders remain (handled directly by the EC2 API for this milestone) | S3 `team8-documents-<Account ID>` (`pages/` cleaned) and CloudWatch Logs | Later |
| 4 | A multi-page PDF finishes YOLO + CRNN processing and status becomes `completed` | EventBridge / SNS event on job completion | `team8-notify-user` | Sends a completion summary (document name, total pages, and spotted word count) to the uploader | Amazon SES / SNS notification topic and CloudWatch Logs | Later |
| 5 | Every night at 02:00 UTC (scheduled storage cleanup) | EventBridge Scheduler (`cron(0 2 * * ? *)`) | `team8-purge-rejected` | Scans `rejected/` and deletes rejected uploads older than 7 days to control S3 storage costs | S3 `team8-documents-<Account ID>` (`rejected/` cleaned) and CloudWatch Logs | Later |

## 3. The first function we will build

| Item | Our answer |
|---|---|
| Function name | `team8-check-document` |
| User story it serves | "As a user, I want to upload a Khmer PDF or scanned image (`.pdf`, `.jpg`, `.jpeg`, `.png`, up to 25 MB) so that invalid or oversized files are automatically separated before word-spotting runs." |
| Trigger | Bucket: `team8-documents-<Account ID>` · Event type: `ObjectCreated:Put` (`PUT`) · Prefix filter: `incoming/` · Suffix filter: *(none — the function checks the extension itself so unsupported files are caught and moved to `rejected/`)* |
| What it reads from the event | Bucket name (`record['s3']['bucket']['name']`) and URL-decoded object key (`urllib.parse.unquote_plus(record['s3']['object']['key'])`) from `event['Records']`, then reads `ContentLength` via `s3.head_object` |
| What it does, step by step | 1. Skip folder markers (keys ending in `/`) or missing keys (`head_object` `ClientError`, making duplicate event deliveries harmless). 2. Verify that the lowercase extension is in `('.pdf', '.jpg', '.jpeg', '.png')` and `0 < size <= 26214400` (25 MB). 3. Copy accepted files to `validated/<filename>` and invalid/oversized files to `rejected/<filename>`. 4. Delete the source object from `incoming/`. 5. Write one summary line to CloudWatch Logs. |
| What it writes, and where | Moves the object to `validated/<filename>` or `rejected/<filename>` in `team8-documents-<Account ID>`, deletes `incoming/<filename>`, and logs one line to `/aws/lambda/team8-check-document`. The EC2 API checks whether the object landed in `validated/` or `rejected/`, updates `team8-db`, and returns an error to the website if rejected. |
| Runtime | Python 3.12 |
| Execution role | `LabRole` |
| Memory and timeout | 128 MB, 10 seconds (`head_object`, `copy_object`, and `delete_object` are server-side S3 operations that complete in well under 1 second for files up to 25 MB; 10 seconds gives safe headroom above the 3-second default) |
| What it writes to CloudWatch Logs | `accepted incoming/sample_khmer.pdf (1482910 bytes) -> validated/sample_khmer.pdf` (or `rejected incoming/notes.docx (41200 bytes) -> rejected/notes.docx`) |
| What happens if it fails | Lambda automatically retries failed asynchronous S3-triggered runs; if copy/delete fails, the file remains in `incoming/` until a retry succeeds, and the error trace is logged in `/aws/lambda/team8-check-document`. |

### Loop check

- Does it write into the bucket that triggers it? **Yes**
- If yes, what stops its own output from starting it again? The S3 trigger uses the prefix filter `incoming/`, while the function only writes objects under `validated/` and `rejected/` and deletes from `incoming/`. Because neither output prefix matches `incoming/`, its own `copy_object` outputs never trigger `team8-check-document` again.

## 4. Event flow

Flow from user upload in the KWS AI web app to `team8-documents-<Account ID>`, the `team8-check-document` Lambda function, and final S3/CloudWatch destinations:

![Event flow for the first function](images/01-event-flow.png)

## 5. Test plan

| # | What we do | What we expect to see |
|---|---|---|
| 1 | Upload a valid PDF `sample_khmer.pdf` (`< 25 MB`) to `incoming/` | `sample_khmer.pdf` appears in `validated/`, is removed from `incoming/`, and CloudWatch Logs shows `accepted incoming/sample_khmer.pdf (...) -> validated/sample_khmer.pdf` |
| 2 | Upload an unsupported file `notes.docx` to `incoming/`, and upload `other/sample.pdf` outside `incoming/` | `notes.docx` is moved to `rejected/notes.docx` and logged as `rejected`; `other/sample.pdf` does not trigger `team8-check-document` |
| 3 | Upload an oversized file (`> 25 MB`) and a valid file with spaces (`khmer report 1.pdf`) to `incoming/` | The oversized file is moved to `rejected/` and logged as `rejected`; `khmer report 1.pdf` is URL-decoded via `unquote_plus` and moved to `validated/khmer report 1.pdf` |
| 4 | Re-send the same S3 event payload for an already-processed file | The function catches `ClientError` on `head_object`, logs `already handled incoming/...`, and exits cleanly without error |

## 6. Evidence (if you built a prototype today)

No AWS prototype has been built or deployed yet; this section and screenshots (`02-trigger.png`, `03-log.png`) will be added once `team8-check-document` is tested in the AWS Learner Lab console.

## 7. Who did what

| Member | Part of the work today |
|---|---|
| Chi Sav Moeng | Reviewed KWS AI user stories, defined where Lambda fits (Section 1), and built the event inventory table (Section 2). |
| La Vireak | Designed `team8-check-document`, including S3 trigger filters, validation rules, resource settings, and the loop check (Section 3). |
| Loeng Pheaktra | Created the `01-event-flow.png` architecture diagram (Section 4) and wrote the upload/rejection/retry test plan (Section 5). |
| IM Chheangngim | Answered the Lambda vs. EC2 and concurrency questions (Section 8), formatted the report, and prepared the pull request for review and merge. |

## 8. Questions

1. **Why is the work of your first function better done by a Lambda function than by the code on your EC2 web server?**
   Validating, sorting, and rejecting raw uploads after they land in S3 does not require heavy compute on `team8-api-a` or `team8-api-b`, and it keeps upload validation decoupled from the FastAPI web tier. Lambda runs only when a file arrives and fits inside the free tier instead of consuming EC2 CPU and memory while idle. It also keeps both EC2 instances free to serve interactive search queries, document browsing, and word-spotting jobs.

2. **Choose one event from your table that would not suit Lambda, or that you marked Later. Why not, or what is missing?**
   Running our core YOLO word-detection and CRNN recognition pipeline itself does not suit Lambda because it requires large PyTorch and Ultralytics dependencies, trained weight checkpoints, and roughly 2.3 GB of memory that are better kept loaded on `team8-api-a` and `team8-api-b` across scans. Within the inventory table, `team8-record-document` is marked **Later** because `team8-db` (RDS PostgreSQL) already stores document metadata directly from the API (so adding DynamoDB now would duplicate state), `team8-clean-pages` is **Later** because the API deletes `pages/` directly for this milestone, and `team8-notify-user` is **Later** because it relies on an EventBridge/SNS job-completion event and an email/notification channel that are not set up in our AWS account yet.

3. **Fifty users upload a file in the same minute. What does Lambda do, and what would your EC2 web server have to do to handle the same work itself?**
   When 50 files land in `incoming/` in the same minute, AWS Lambda automatically spins up concurrent execution instances in parallel to validate and move all 50 files in roughly a second each with no manual scaling. If `team8-api-a` and `team8-api-b` handled all 50 file validations, copies, and rejections directly alongside word-spotting scans, concurrent requests would compete for worker threads, CPU, memory, and network bandwidth, slowing down search and viewer pages unless we scaled out more EC2 instances behind `team8-alb` or added an explicit background queue.

---

## Before the leader sends

- [x] Every name follows the naming rules above.
- [x] The event inventory has at least four rows from at least two user stories.
- [x] Section 3 is complete, including the loop check.
- [x] Every picture shows in the Workspace tab of the course website.
- [x] The pull request is merged into `main`.
- [x] The Lab 6 resources are deleted, and any prototype function and bucket are either deleted or named by the rules above.
