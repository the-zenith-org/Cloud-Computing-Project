# Proposal and Architecture Design

- **Team:** Team 8
- **App name:** Khmer Word Spotting
- **Team repository URL:** https://github.com/the-zenith-org/Cloud-Computing-Project
- **Report written by:** Im Chheangngim, La Vireak, Loeng Pheaktra, Chi Sav Moeng
- **Date:** 23 December 2026

## 1. The problem and the users

Many Khmer documents exist only as scans, so Ctrl+F finds nothing in them. Students, archive staff and office workers have to read page after page to find one name or word. With Khmer Word Spotting, they upload a scanned PDF or photo, search for a word, and open the page with that word highlighted. Our app runs on one computer today. We need the cloud so that several people can share one collection, files survive the loss of a server, and two servers can share the work of reading long scans.

## 2. Features

### Minimum features (we commit to these)

| # | User story | How we will show it works in the demo |
|---|---|---|
| 1 | As a reader, I want to upload a scanned Khmer PDF so that I can search its words. | Upload an 8-page scan, choose a detection model, wait for processing to finish, and show the number of words found. |
| 2 | As a reader, I want to search for a Khmer word so that I can find the pages it is on. | Type a word from the scan and open the list of results. |
| 3 | As a reader, I want to see the word highlighted on the page so that I can check the result. | Click a result. The page opens with a box around the word. |
| 4 | As a reader, I want to delete a document so that it no longer appears in my searches. | Delete the scan and repeat the search. Its results are gone. |

### Stretch goals (only after the minimum works)

- HTTPS for the website and API through CloudFront
- User accounts, so readers see only their own documents
- Search that finds a word even when the app misread one character

## 3. Architecture

[Explore the architecture in Archboard](https://archboard.rathpisey.site/share/qT_-HfvG3lWYwq7HikmG_g)

![Architecture diagram](../architecture/architecture.svg)

### How a request moves through it

User story 1, step by step. The browser has already loaded the website from `team8-web`.

1. The user's browser sends the file to `team8-alb`, which passes it to `team8-api-a` or `team8-api-b`.
2. The API records the document in `team8-db` (with an initial pending status) and saves the raw file under `incoming/` in `team8-documents`.
3. The new file triggers `team8-check-document`, which moves it to `validated/`, or to `rejected/` if its type or size is wrong. The API briefly checks `validated/` vs. `rejected/` (and updates the status in `team8-db`), so if the file is rejected the website shows an error instead of starting processing.
4. The user chooses a detection model and starts processing. The API reads the file from `validated/`, finds and reads the words, writes each word and its position to `team8-db`, and saves the page images under `pages/`.
5. The user sees the number of words found and can search the document. For user story 4 (delete), the API removes the document from `team8-db` and deletes its files from `validated/` and `pages/` in `team8-documents`.

### Design decisions

| Decision | Why | What we give up |
|---|---|---|
| Two Availability Zones | The API keeps running if one instance or its zone fails. | We pay for two instances all month. |
| RDS PostgreSQL in a private subnet, open only to the API instances | Our code already uses PostgreSQL, and our search matches parts of words. | The database runs in one zone. A standby in the second zone would double its cost. |
| Recognition models on EC2 | The models used about 2.3 GB of memory in our test and took about 50 seconds for 17 pages. An EC2 instance keeps them loaded between scans. | Searches may be slower while a long scan is running. |
| No NAT gateway | We install the code and models in a machine image (AMI) from a temporary public subnet, and the private instances reach S3 through a free gateway endpoint. This saves about 33 USD a month. | Every code change needs a new AMI. |

### If one Availability Zone fails

If `us-east-1b` fails, we lose `team8-api-b`, and `team8-api-a` handles all requests. If `us-east-1a` fails, we lose `team8-api-a` and `team8-db`. The website still loads, but uploads and search stop until we restore the database from a backup in `us-east-1b`.

## 4. AWS services

| Service | Block name(s) in the diagram | What it does in our app | Why this service (one line) |
|---|---|---|---|
| Amazon VPC | `team8-vpc`, `team8-public-a`, `team8-public-b`, `team8-app-a`, `team8-app-b` | Separates the public load balancer from the private API and database | It keeps the API and database off the public internet. |
| Elastic Load Balancing | `team8-alb` | Shares API requests between the two instances | It stops sending requests to an instance that fails its health check. |
| Amazon EC2 | `team8-api-a`, `team8-api-b` | Runs the API and the recognition models | It gives the models enough memory and keeps them loaded. |
| Amazon RDS for PostgreSQL | `team8-db` | Stores documents, words and their positions | It runs the database our code already uses and backs it up. |
| Amazon S3 | `team8-web`, `team8-documents` | Hosts the website and stores PDFs and page images | Both API instances can read the same files. |
| AWS Lambda | `team8-check-document` | Checks each upload and sorts it into `validated/` or `rejected/` | It runs only when a file arrives, so the API does not spend time on bad files. |

The real bucket names end with our account ID because S3 bucket names must be unique, for example `team8-documents-<Account ID>`.

## 5. Cost estimate

This estimate covers one month in `us-east-1` with every resource running all the time.

- **Shared link to the estimate:** [AWS Pricing Calculator estimate](https://calculator.aws/#/estimate?id=f2cdaa5e0c0ae5cccc08ffde3f305c89688bce7f)
- **Monthly total (USD):** 97.98
- **The three most expensive items:** EC2, the load balancer and RDS

| Item | Settings | Monthly cost (USD) |
|---|---|---:|
| Amazon EC2 | 2 × `t3.medium`, Linux, On-Demand, 30 GB gp3 each | 65.54 |
| Elastic Load Balancing | 1 Application Load Balancer, 0.05 GB per hour | 16.72 |
| Amazon RDS for PostgreSQL | 1 × `db.t3.micro`, Single-AZ, 20 GB gp2 | 15.44 |

S3 costs 0.28 USD for 10 GB, and our 1,000 Lambda runs fit in the free tier. The total leaves out the load balancer's public IPv4 addresses, about 7.30 USD a month.

![Pricing Calculator estimate summary](images/01-cost-estimate.png)

At this rate, 50 USD would last about two weeks. After every session we will stop both EC2 instances and `team8-db`, and delete `team8-alb` because a load balancer cannot be stopped. A four-hour session then costs about 0.50 USD, and storage costs about 7 USD a month. AWS restarts a stopped database after seven days, so we will check it every week.

## 6. Team and roles

| Member | Student ID | Role | Owns in the diagram | Backup for |
|---|---|---|---|---|
| Loeng Pheaktra | e20220993 | Infrastructure | VPC, subnets, load balancer, instances | Backend |
| La Vireak | e20251458 | Backend | API, database, Lambda function | Infrastructure |
| Chi Sav Moeng | e20220753 | Frontend | Website, how it calls the API | Quality and documents |
| Im Chheangngim | e20221459 | Quality and documents | The diagram file, README, this report | Frontend |

## 7. Risks

| Risk | What we will do if it happens |
|---|---|
| Processing is too slow or runs out of memory on `t3.medium`. | Use `t3.large` (8 GB) for the demo and upload shorter scans. |
| Moving file storage from the server's disk to S3 takes longer than planned. | Run one API instance until both can read the files from S3. |
| The Learner Lab blocks a service or setting we need. | Test every service in the first week. If the Lambda trigger is blocked, the API will check the files itself, as it does now. |
| Someone leaves resources running and uses up the credit. | Check the remaining credit after each session and continue in another member's account if needed. |
| Only Vireak knows how to set up the recognition models. | Follow the setup steps in the README, which Vireak will write and Pheaktra will test. |

## 8. Plan until the next milestone

| Task | Owner | Done when | Due |
|---|---|---|---|
| Create the VPC, subnets, security groups and S3 endpoint | Loeng Pheaktra | A private instance can list the files in `team8-documents` | 29 Dec 2026 |
| Store PDFs and page images in S3 | La Vireak | Both API instances can open the same uploaded file | 2 Jan 2027 |
| Create `team8-db` and connect the API | La Vireak | Documents are still listed after the API restarts | 4 Jan 2027 |
| Build the AMI with the recognition models | Loeng Pheaktra | An 8-page scan finishes on `t3.medium` | 5 Jan 2027 |
| Publish the website on `team8-web` | Chi Sav Moeng | Search works from the S3 website address (with CORS allowed on the API) | 7 Jan 2027 |
| Build `team8-check-document` and its S3 trigger | La Vireak | A valid `.pdf` or image with spaces moves to `validated/`, a `.docx` or `> 25 MB` file moves to `rejected/`, a duplicate event is skipped, and CloudWatch Logs shows the result | 8 Jan 2027 |
| Test all four user stories with each API instance stopped in turn | Im Chheangngim | Every story works with either instance stopped (while `team8-db` stays up in `us-east-1a`), and the results are in the README | 10 Jan 2027 |
