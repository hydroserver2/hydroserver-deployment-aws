# HydroServer AWS Deployment Template

This repository is a template for deploying [**HydroServer**](https://www.hydroserver.org) to
[**Amazon Web Services**](https://aws.amazon.com) (AWS). It contains GitHub Actions workflows that use
[**Terraform**](https://developer.hashicorp.com/terraform) infrastructure-as-code (IaC) to provision, update, and tear
down HydroServer deployments. The guide below walks you through creating your own copy of this repository, setting up
a new deployment, managing existing deployments, and tearing deployments down.

---

## About This Template

This repository is an example that organizations can copy as a starting point for their own HydroServer deployments.
Once you create a repository from it, that repository is yours: you choose its settings, maintain it, and decide which
later changes from this template to adopt, if any.

- **No migration guarantees.** This template may change at any time, including replacing AWS services or renaming
  resources and variables. If you bring later changes from this template into your repository, review the Terraform
  plan carefully before applying it. We don't document or script migrations beyond what Terraform does on its own, and
  some changes may replace or remove resources.
- **HydroServer upgrades are separate.** Deploying a new HydroServer release by changing **HYDROSERVER_VERSION** is a
  normal part of using this template, and the workflows run HydroServer's database migrations for you. See
  [Update a HydroServer Deployment](#update-a-hydroserver-deployment).
- **Adjust it to fit your organization.** The defaults favor a small, low-cost deployment. Review the configuration,
  IAM policy, and network settings against your organization's own requirements before deploying to production.

### Architecture

Each deployment runs HydroServer's web service, Celery worker, and Celery scheduler on **ECS Fargate**, with an
**RDS PostgreSQL** database, an **ElastiCache** cache and task queue, and **S3** buckets for static and media files.
The Celery worker, Celery scheduler, and ElastiCache are optional (see **CELERY_ENABLED**). **CloudFront** serves
HydroServer at your domain: it sends `/static/*` and `/media/*` to the buckets and everything else to an internal load
balancer in front of the web service. **AWS WAF** filters and rate limits requests before they reach CloudFront's
origins.

![HydroServer AWS architecture](doc/architecture.png)

### Prerequisites

- An **AWS account** that will host HydroServer, and permission to create IAM roles and policies, an IAM OIDC identity
  provider, an S3 bucket, and ACM certificates in it.
- A **GitHub organization or account** where you can create a repository with GitHub Actions and
  [environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
  enabled.
- A **domain or subdomain** for HydroServer, with access to its DNS records.
- The [**AWS CLI**](https://aws.amazon.com/cli/) for the one-time account setup.

Terraform doesn't need to be installed locally to deploy. The workflows install a pinned version.

---

## Provision a HydroServer Deployment

### Create Your Repository

1. On this repository's GitHub page, select **Use this template** → **Create a new repository**, and create the new
   repository in your organization. A private repository is recommended.
2. Replace the example values used throughout this guide (such as `hydroserver.example.org`) with your own as you go.

Each GitHub environment in your repository is one HydroServer deployment (e.g., `dev`, `stage`, `prod`).

### GitHub Environment Setup

1. In your repository, create a new environment with a short, unique name (e.g., `dev`, `stage`, `prod`).
   - Under **Deployment branches and tags**, choose *Selected branches and tags* and add the branches deployments run
     from (e.g., `main`). AWS only grants workflow access to jobs running in an environment.
   - Add the environment name to the deployer role's trust policy (see *AWS Account Setup*, *Step 6*). Workflows
     can't authenticate to AWS from an environment that isn't listed there.
2. Create the following variables in the GitHub environment:

   - **PROXY_BASE_URL**  
     The base URL HydroServer will be served from, including the HTTP scheme.  
     *Example*: `https://hydroserver.example.org`

   - **HYDROSERVER_VERSION**  
     The tag of the HydroServer release you want to deploy. See https://github.com/hydroserver2/hydroserver/releases.
     This variable is required, and `latest` isn't allowed. To deploy a new release, change this value and rerun the
     *Apply HydroServer Deployment* workflow. This template only deploys HydroServer v2 releases.  
     *Example*: `v2.0.0`

     *WARNING*: Don't deploy prerelease builds (e.g., `v2.0.0b7`) to production instances. These builds are meant to
     be used for dev and test instances and may break Django's database migration history.

   - **PUBLIC_ACCESS_ENABLED**  
     Controls whether HydroServer is reachable from the internet. While this is `false`, Terraform creates the
     CloudFront distribution disabled and doesn't let CloudFront read the static and media buckets. This should be set
     to `false` during initial set up. After the services are created, AWS account administrators should resolve
     anything that would block a public CloudFront distribution (see
     [HydroServer Terraform Apply Workflow](#hydroserver-terraform-apply-workflow)). Then change this value to `true`
     and rerun the *Apply HydroServer Deployment* workflow. The buckets and load balancer are never public themselves,
     so HydroServer is only reachable at `PROXY_BASE_URL`.

   - **PREVENT_DATA_DELETION**  
     Controls whether the *Teardown HydroServer Deployment* workflow can be run, and prevents deletion of the RDS
     database and media bucket. This can be set to `false` for testing or development deployments, but should always
     be set to `true` for production instances.

   - **PREVENT_SERVICE_DELETION**  
     Turns on deletion protection for the load balancer and prevents deletion of a static bucket that still has files
     in it. Set this to `false` before running the *Teardown HydroServer Deployment* workflow.  
     *Default*: `true`

3. Create the following secret in the GitHub environment:

   - **SMTP_URL**  
     The URL of the mail server HydroServer uses to send account emails, such as password resets and verification
     emails. Also set **AUTO_EMAIL** (see [HydroServer Configuration Settings](#hydroserver-configuration-settings)) to
     an address this mail server is allowed to send from.

### AWS Account Setup

1. Choose the **AWS account** that will host HydroServer. Each account can host multiple deployments if environment
   names are unique. Every resource Terraform creates is named `hs-<environment>` (or starts with it) and tagged with
   `hydroserver:environment`.
2. Create a private **S3 bucket** to store Terraform state, in the region HydroServer will be deployed in. The bucket
   name must be globally unique.
   ```
   aws s3api create-bucket --bucket <bucket-name> --region <region> \
     --create-bucket-configuration LocationConstraint=<region>
   aws s3api put-public-access-block --bucket <bucket-name> \
     --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
   aws s3api put-bucket-versioning --bucket <bucket-name> --versioning-configuration Status=Enabled
   ```
   Leave out `--create-bucket-configuration` in `us-east-1`. Versioning lets earlier state versions be restored if a
   deployment needs to be rolled back.
   - Add a lifecycle rule that deletes saved Terraform plans (stored under `plans/`) after 14 days. Save the following
     as `lifecycle.json`:
     ```json
     {"Rules": [
       {"ID": "expire-saved-plans", "Status": "Enabled", "Filter": {"Prefix": "plans/"},
        "Expiration": {"Days": 14}, "NoncurrentVersionExpiration": {"NoncurrentDays": 1}}
     ]}
     ```
     Then run `aws s3api put-bucket-lifecycle-configuration --bucket <bucket-name> --lifecycle-configuration file://lifecycle.json`.
     This replaces any lifecycle rules already on the bucket, so check for existing rules first with
     `aws s3api get-bucket-lifecycle-configuration --bucket <bucket-name>` and merge them in.
3. Use **AWS Certificate Manager** in **us-east-1** to request a public certificate for the domain/subdomain HydroServer
   will use, and complete its DNS validation. CloudFront only uses certificates from us-east-1. If HydroServer will be
   deployed in a different region, request a second certificate for the same domain in that region for the load
   balancer.
   - Choose **RSA 2048** or **ECDSA P 256** as the key algorithm. The load balancer doesn't accept larger RSA keys.
   - The certificate must be **Issued** before the first deployment.
4. Create an **IAM OIDC identity provider** to connect GitHub Actions to the AWS account. This only needs to be done
   once per account.
   ```
   aws iam create-open-id-connect-provider \
     --url https://token.actions.githubusercontent.com \
     --client-id-list sts.amazonaws.com
   ```
5. Create an **IAM policy** for Terraform to provision and manage AWS services. Copy
   [`iam/terraform-deployer-policy.json`](iam/terraform-deployer-policy.json), replace `<ACCOUNT_ID>` and
   `<TERRAFORM_BUCKET>`, and create it:
   ```
   aws iam create-policy --policy-name hydroserver-terraform --policy-document file://terraform-deployer-policy.json
   ```
   See [Required IAM Permissions](#required-iam-permissions-for-the-terraform-aws-role) for what the policy allows.
6. Create an **IAM role** for provisioning AWS services that GitHub Actions can assume. Save the following as
   `trust-policy.json`, replacing `<account-id>`, `<org>`, and `<repo>`, and listing every GitHub environment that
   deploys to this account:
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": {"Federated": "arn:aws:iam::<account-id>:oidc-provider/token.actions.githubusercontent.com"},
       "Action": "sts:AssumeRoleWithWebIdentity",
       "Condition": {
         "StringEquals": {
           "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
           "token.actions.githubusercontent.com:sub": [
             "repo:<org>/<repo>:environment:dev",
             "repo:<org>/<repo>:environment:stage",
             "repo:<org>/<repo>:environment:prod"
           ]
         }
       }
     }]
   }
   ```
   The `sub` values must match GitHub's token exactly, including case. Some organizations configure GitHub to include
   the organization and repository IDs in the subject (`repo:<org>@<org-id>/<repo>@<repo-id>:environment:<name>`). If
   a workflow fails with `Not authorized to perform sts:AssumeRoleWithWebIdentity`, find the failed
   `AssumeRoleWithWebIdentity` event in CloudTrail *Event history* (in **AWS_REGION**). Its `userIdentity` shows the
   subject GitHub sent, which you can copy into the trust policy.

   Then create the role and attach the policy from *Step 5*. Some workflows run for more than an hour, so the role's
   maximum session duration must be two hours:
   ```
   aws iam create-role --role-name hydroserver-terraform \
     --assume-role-policy-document file://trust-policy.json --max-session-duration 7200
   aws iam attach-role-policy --role-name hydroserver-terraform \
     --policy-arn arn:aws:iam::<account-id>:policy/hydroserver-terraform
   ```
   If you create the role in the AWS console instead, choose *Custom trust policy*, and after creating it, edit the
   role's *Maximum session duration* to 2 hours. Otherwise workflows fail with
   `The requested DurationSeconds exceeds the MaxSessionDuration set for this role`.
7. In the GitHub environment for the deployment, create the following additional variables.

   - **AWS_REGION**  
     The AWS region HydroServer will be deployed in. Choose a region physically near where most HydroServer users will
     be located if possible. `us-east-1` is simplest, because one certificate then covers both CloudFront and the
     load balancer.  
     *Example*: `us-east-1`

   - **AWS_ACCOUNT_ID**  
     The ID of the AWS account from *Step 1*. Terraform refuses to run against any other account.  
     *Example*: `123456789012`

   - **TERRAFORM_BUCKET**  
     The name of the S3 bucket you created in *Step 2*. This bucket will store the Terraform state generated by the
     GitHub Actions workflows in this repository. To avoid untracked AWS resources, never delete or modify this bucket
     or its contents unless all HydroServer deployments within the account have been fully decommissioned using the
     *Teardown HydroServer Deployment* workflow.

   - **CLOUDFRONT_CERTIFICATE_ARN**  
     The ARN of the us-east-1 certificate you created in *Step 3*.  
     *Example*: `arn:aws:acm:us-east-1:123456789012:certificate/0f1e2d3c-...`

   - **ALB_CERTIFICATE_ARN**  
     The ARN of the regional certificate you created in *Step 3*. Only required when **AWS_REGION** isn't
     `us-east-1`.

   - **AWS_ROLE_ARN**  
     The ARN of the role you created in *Step 6*. Terraform will use this role to provision necessary HydroServer
     resources in AWS.  
     *Example*: `arn:aws:iam::123456789012:role/hydroserver-terraform`

   - **IAM_PERMISSIONS_BOUNDARY_ARN**  
     The ARN of an IAM permissions boundary to attach to the roles Terraform creates for ECS. Only needed if the
     account requires one.  
     *Default*: `` (no boundary)

### HydroServer Configuration Settings

The following optional variables in your GitHub environment configure HydroServer and the services it runs on.

#### Application

- **DEBUG_ENABLED**  
  Enables Django debug features. This should only be set to `True` for development instances, and `False` for testing
  and production instances.  
  *Default*: `False`

- **LOG_FORMAT**  
  The format HydroServer emits application logs in.  
  *Default*: `json`

- **LOG_RETENTION_DAYS**  
  The number of days CloudWatch keeps HydroServer container logs and WAF logs.  
  *Default*: `30`

- **ALLOWED_HOSTS**  
  A comma-separated list of host/domain names HydroServer is allowed to serve.  
  *Example*: `hydroserver.example.org,hydroserver-stage.example.org`  
  *Default*: `` (empty)

- **CSRF_TRUSTED_ORIGINS**  
  A comma-separated list of trusted origins, including the HTTP scheme, that are allowed to authenticate with
  HydroServer's APIs, such as a separately hosted web app.  
  *Example*: `https://app.example.org`  
  *Default*: `` (empty)

- **NOINDEX_ENABLED**  
  Tells search engines not to index HydroServer when set to `True`.  
  *Default*: `False`

- **SESSION_COOKIE_NAME**  
  The name of HydroServer's session cookie.  
  *Default*: `hs_session`

- **SERVICE_ACCOUNT_EMAIL_DOMAIN**  
  The email domain used for HydroServer's auto-generated service account emails.  
  *Default*: `hydroserver.local`

- **AUTO_EMAIL**  
  The email address HydroServer sends account management emails from, such as password reset and verification
  emails. Set this for any deployment that sends email, and make sure the mail server in the **SMTP_URL** secret is
  allowed to send from it. The default isn't a deliverable address.  
  *Example*: `no-reply@hydroserver.example.org`  
  *Default*: `no-reply@127.0.0.1:1025`

- **ACCOUNT_SIGNUP_ENABLED**  
  Allows anyone to register accounts on HydroServer when set to `True`. If set to `False`, all regular user accounts
  will need to be created by HydroServer administrators.  
  *Default*: `True`

- **ACCOUNT_OWNERSHIP_ENABLED**  
  Allows new users to immediately create and own workspaces upon account creation when set to `True`. If set to
  `False`, HydroServer administrators will need to upgrade user accounts to allow workspace creation or ownership.  
  *Default*: `True`

- **SOCIALACCOUNT_SIGNUP_ONLY**  
  Restricts user sign-up to third-party identity providers (e.g., Google) when set to `True`.  
  *Default*: `False`

- **IDP_OIDC_ENABLED**  
  Enables HydroServer's OIDC identity provider feature when set to `True`. The RSA private key HydroServer uses to
  sign OIDC tokens is generated automatically by Terraform and stored in Secrets Manager.  
  *Default*: `False`

- **MEDIA_STORAGE_ENABLED**  
  Enables media file storage in HydroServer when set to `True`.  
  *Default*: `True`

- **API_RATE_LIMITS**  
  Limits how many API requests a client can make, as a JSON object with an `anonymous` rate (per client) and an
  `authenticated` rate (per user). Rates are `<count>/<period>`, where the period is `s`, `m`, `h` or `d`. Leave out a
  key to not limit that kind of client, or set the whole value to `false` to turn API rate limiting off. These limits
  apply on top of **WAF_RATE_LIMIT**, so raise `authenticated` if data loaders post more often.  
  *Default*: `{"anonymous": "300/m", "authenticated": "1000/m"}`

- **ACCOUNT_RATE_LIMITS**  
  Limits sign-in, signup, password reset and verification email attempts, as a JSON object of
  [django-allauth rate limits](https://docs.allauth.org/en/latest/account/rate_limits.html). `{}` uses allauth's
  defaults, and any keys you set override them (e.g. `{"login_failed": "5/m/ip"}`). Set to `false` to turn account
  rate limiting off.  
  *Default*: `{}`

#### Database

- **RDS_INSTANCE_CLASS**  
  The instance class used for HydroServer's RDS database, which sets its vCPUs and memory. See
  https://aws.amazon.com/rds/postgresql/pricing/ for additional details.  
  *Default*: `db.t4g.micro`

- **RDS_ENGINE_VERSION**  
  The PostgreSQL version installed on HydroServer's RDS database. HydroServer requires the use of PostgreSQL, but this
  variable can be used to periodically update the version of PostgreSQL used by HydroServer. Major version upgrades
  also replace the database's parameter group.  
  *Default*: `17`

- **RDS_ALLOCATED_STORAGE**  
  The disk size allocated to HydroServer's RDS database, in gigabytes. The minimum is `20`.  
  *Default*: `20`

- **RDS_BACKUP_ENABLED**  
  Enables daily backups for the RDS database when set to `true`. This variable must be set to `true` to enable staging
  data from this environment to another environment (such as staging production data to a testing instance).  
  *Default*: `true`

- **RDS_BACKUP_COUNT**  
  The number of days RDS will retain daily backups if backups are enabled, up to `35`.  
  *Default*: `14`

#### Web Service

- **GUNICORN_WORKERS**  
  The number of Gunicorn web workers per web service container. This should be adjusted based on the number of vCPUs
  allocated to each web service container using the formula: `(2 x $vcpu_cores) + 1`.  
  *Default*: `3`

- **GUNICORN_THREADS**  
  The number of threads each Gunicorn worker uses, so each web container handles workers × threads requests at once
  (12 by default). Each thread can hold its own database connection, so keep `ECS_WEB_MAX_COUNT × workers × threads`,
  plus the Celery worker concurrency, under the RDS instance's connection limit, which RDS sets from the instance
  class's memory (about 80 for `db.t4g.micro`).  
  *Default*: `4`

- **ECS_WEB_CPU**  
  The number of vCPUs assigned to each web service container: `0.25`, `0.5`, `1`, `2`, `4`, `8`, or `16`.  
  *Default*: `1`

- **ECS_WEB_MEMORY**  
  The amount of memory, in GB, assigned to each web service container. Fargate only allows certain amounts for each
  CPU size (for 1 vCPU, 2 to 8 GB), and the plan fails if the combination isn't allowed. See
  https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html#fargate-tasks-size.  
  *Default*: `2`

- **ECS_WEB_MIN_COUNT**  
  The minimum number of web service containers ECS will maintain.  
  *Default*: `1`

- **ECS_WEB_MAX_COUNT**  
  The maximum number of web service containers ECS will maintain. ECS adds containers, up to this number, when the web
  service's average CPU utilization stays above **ECS_WEB_CPU_TARGET**.  
  *Default*: `1`

- **ECS_WEB_CPU_TARGET**  
  The average CPU utilization, in percent, that ECS scales the web service to stay near.  
  *Default*: `60`

- **ECS_INIT_CPU**  
  The number of vCPUs assigned to the one-off containers that run management commands (`migrate`, `collectstatic`,
  and admin account creation).  
  *Default*: `1`

- **ECS_INIT_MEMORY**  
  The amount of memory, in GB, assigned to the one-off management command containers.  
  *Default*: `2`

#### Background Tasks

- **CELERY_ENABLED**  
  Runs a Celery worker, a Celery scheduler and ElastiCache for HydroServer's background tasks when set to `True`. When
  set to `False`, Terraform doesn't create those resources (and removes them from an existing deployment),
  HydroServer's web service runs background tasks itself, and HydroServer caches in the database. The other settings
  in this section have no effect when this is `False`. Switching it removes or recreates ElastiCache, which loses any
  queued tasks and starts the cache empty.  
  *Default*: `True`

- **ECS_WORKER_CPU**  
  The number of vCPUs assigned to each Celery worker container.  
  *Default*: `1`

- **ECS_WORKER_MEMORY**  
  The amount of memory, in GB, assigned to each Celery worker container.  
  *Default*: `2`

- **ECS_WORKER_COUNT**  
  The number of Celery worker containers ECS runs. Workers share one task queue, so adding containers increases how
  many background tasks run at once.  
  *Default*: `1`

- **CELERY_WORKER_CONCURRENCY**  
  The number of tasks each Celery worker container runs at once. Keep this close to the container's vCPU count unless
  tasks spend most of their time waiting on network or database calls.  
  *Default*: `2`

- **ECS_SCHEDULER_CPU**  
  The number of vCPUs assigned to the Celery scheduler container. Exactly one scheduler container always runs. During
  an update, ECS stops the old scheduler before starting the new one.  
  *Default*: `1`

- **ECS_SCHEDULER_MEMORY**  
  The amount of memory, in GB, assigned to the Celery scheduler container.  
  *Default*: `2`

- **ELASTICACHE_NODE_TYPE**  
  The node type used for HydroServer's ElastiCache cache and task queue.  
  *Default*: `cache.t4g.micro`

- **ELASTICACHE_ENGINE**  
  The ElastiCache engine, `valkey` or `redis`. Valkey is compatible with Redis and costs less.  
  *Default*: `valkey`

- **ELASTICACHE_ENGINE_VERSION**  
  The version of the ElastiCache engine. The version must exist for the selected **ELASTICACHE_ENGINE**, so change
  this too when switching to `redis` (e.g., `7.1`).  
  *Default*: `8.0`

#### Monitoring

- **NOTIFICATION_EMAILS**  
  A comma-separated list of email addresses that will receive CloudWatch alarm notifications (uptime, API error
  rate/latency, ECS and RDS resource saturation, and RDS availability and backup failures). Unlike most other
  configuration variables, this one is never inherited from **SOURCE_ENVIRONMENT** and must be set per environment.
  AWS emails each address a subscription confirmation link after the next apply, and nothing is sent to an address
  until it's confirmed. When **AWS_REGION** isn't `us-east-1`, each address gets a second confirmation for the uptime
  alarm.  
  *Example*: `alice@example.org,bob@example.org`  
  *Default*: `` (no email subscriptions are created)

- **ALERT_5XX_THRESHOLD**  
  The rate (requests/second, sustained over 5 minutes) of HTTP 5xx responses from the web service that will trigger a
  CloudWatch alarm.  
  *Default*: `1`

- **ALERT_4XX_THRESHOLD**  
  The rate (requests/second, sustained over 5 minutes) of HTTP 4xx responses from the web service that will trigger a
  CloudWatch alarm.  
  *Default*: `20`

- **ALERT_LATENCY_THRESHOLD_MS**  
  The p99 request latency (in milliseconds) that will trigger a CloudWatch alarm.  
  *Default*: `3000`

- **ALERT_CPU_UTILIZATION_THRESHOLD**  
  The average CPU utilization (as a fraction of 1.0) that will trigger a CloudWatch alarm for the ECS services and
  RDS.  
  *Default*: `0.8`

- **ALERT_MEMORY_UTILIZATION_THRESHOLD**  
  The average memory utilization (as a fraction of 1.0) that will trigger a CloudWatch alarm for the ECS services and
  RDS.  
  *Default*: `0.8`

- **ALERT_DISK_UTILIZATION_THRESHOLD**  
  The disk utilization (as a fraction of 1.0) that will trigger a CloudWatch alarm for RDS.  
  *Default*: `0.8`

#### CloudFront and WAF

- **CLOUDFRONT_PRICE_CLASS**  
  The CloudFront price class, which limits the edge locations that serve HydroServer: `PriceClass_100` (North America
  and Europe), `PriceClass_200` (adds most other regions), or `PriceClass_All`. Users far from the included locations
  are still served, with higher latency. See https://aws.amazon.com/cloudfront/pricing/ for additional details.  
  *Default*: `PriceClass_100`

- **WEB_SERVICE_TIMEOUT**  
  The number of seconds CloudFront waits for a response from the web service before returning an error. CloudFront
  allows up to `60` without a quota increase.  
  *Default*: `30`

- **WAF_RATE_LIMIT**  
  The number of requests per minute a single client IP can send to the web service before WAF responds with
  `429 Too Many Requests`. Clients behind a shared NAT, such as a group of sensors at one site, share this limit.
  Static and media files aren't counted. The minimum is `10`.  
  *Default*: `1000`

- **WAF_AUTH_RATE_LIMIT**  
  The number of `POST` requests per minute a single client IP can send to `/accounts/` and `/identity/` (sign-in,
  signup, password reset and verification emails) before WAF responds with `429 Too Many Requests`. The minimum is
  `10`.  
  *Default*: `30`

- **WAF_THROTTLE_ENABLED**  
  Throttles clients over **WAF_RATE_LIMIT**. When set to `false`, WAF only logs the requests it would throttle. See
  [Review WAF Logs](#review-waf-logs).  
  *Default*: `true`

- **WAF_AUTH_THROTTLE_ENABLED**  
  Throttles clients over **WAF_AUTH_RATE_LIMIT**. When set to `false`, WAF only logs the requests it would throttle.  
  *Default*: `true`

- **WAF_RULES_ENABLED**  
  Blocks requests that match WAF's managed rules (Log4j and known bad inputs, path traversal, known bad bots, and
  other common attacks) with `403 Forbidden`. When set to `false`, WAF only logs the requests it would block.  
  *Default*: `true`

#### Tagging

- **AWS_PROJECT_TAG**  
  The value of the `Project` tag added to every AWS resource Terraform creates that supports tags, and to the ECS
  tasks the workflows start. Useful for cost allocation and organization tag policies.  
  *Default*: `hydroserver`

### HydroServer Terraform Apply Workflow

Every deployment is planned and reviewed before it's applied, using two runs of the *Apply HydroServer Deployment*
workflow:

1. **Plan.** Select *Run workflow*, choose the branch and environment, set *mode* to `plan`, then click *Run workflow*.
   When it finishes, open the run's summary. It shows the plan run ID, the change count, and the full plan.
2. **Review** the plan. If anything looks wrong, fix the configuration and plan again.
3. **Apply.** Run the workflow again on the same branch and environment, with *mode* set to `apply` and the plan run ID
   from step 1. Leave *migrate* and *collectstatic* checked unless the change is infrastructure-only. After a
   successful apply, the workflow runs `migrate` and then `collectstatic`, and the run fails if either command fails.
   The output of each command is shown in the run log.

The apply run only applies the saved plan. It fails without changing anything if no plan run ID is given, the plan
doesn't exist or is older than 14 days, the plan was made on a different branch, or anything has been applied to the
environment since the plan was made. In those cases, run a new plan.

For a new deployment:

1. Plan and apply as described above. A first apply takes 20–30 minutes, mostly waiting for RDS, ElastiCache and
   CloudFront.
2. After the apply finishes successfully, AWS administrators should:
   - Make sure no organization policy (SCP) or account setting blocks a public CloudFront distribution, or a bucket
     policy that lets CloudFront read the static and media buckets. If one does, add an exception for resources
     tagged `hydroserver:environment`.
   - Create a **CNAME record** in the domain's DNS pointing to the CloudFront distribution's domain name. The apply
     log prints it as `cloudfront_domain_name` (e.g., `d1234abcd.cloudfront.net`). It's also listed in the CloudFront
     console. If the domain is hosted in Route 53, use an alias record instead.
3. Update **PUBLIC_ACCESS_ENABLED** to `true` in the GitHub environment, then plan and apply again.
4. Verify HydroServer is running at the configured domain.
5. [Create a HydroServer admin account](#create-a-hydroserver-admin-account), then see the
   [HydroServer documentation](https://hydroserver.org/hosting-and-deployment/how-to/using-the-administrator-dashboard.html)
   for completing the deployment.

## Update a HydroServer Deployment

1. Adjust GitHub environment variables described in the previous section as needed. To deploy a new HydroServer
   release, change **HYDROSERVER_VERSION**.
2. Plan, review, and apply using the *Apply HydroServer Deployment* workflow, as described in
   [HydroServer Terraform Apply Workflow](#hydroserver-terraform-apply-workflow).

If a new web service version doesn't pass its health checks, ECS rolls back to the previous version and the apply
fails.

## Run HydroServer Setup Commands

The *Apply HydroServer Deployment* workflow runs `migrate` and `collectstatic` after each apply. To run them again
without planning and applying (for example, after an apply where one of them failed):

1. Run the *Run HydroServer Setup Commands* workflow and select the environment.
2. Check *Apply database migrations* to run `migrate`, *Collect static files* to run `collectstatic`, or both. Both
   are unchecked by default, and the workflow does nothing if neither is checked.

Each command runs as a one-off ECS task using the deployment's current HydroServer version. The run fails if the
command fails, and the command's output is shown in the run log.

## Create a HydroServer Admin Account

1. Ensure the GitHub environment has an **SMTP_URL** secret pointing to a working mail server, and an **AUTO_EMAIL**
   variable with the address to send from. HydroServer uses them to send password reset emails.
2. Run the *Create HydroServer Admin Account* workflow with the admin's email address. First and last name are
   optional and only used for new accounts.
   - If no account uses that email, an admin account is created without a password.
   - If an account already uses that email (including accounts created through third-party sign-in), it's promoted
     to admin and otherwise left unchanged.
3. For a new account, the admin goes to `<PROXY_BASE_URL>/reset-password`, enters their email, and follows the
   emailed link to set a password.

## Review WAF Logs

WAF blocks requests that match its managed rules with `403 Forbidden`, and throttles clients over **WAF_RATE_LIMIT**
or **WAF_AUTH_RATE_LIMIT** with `429 Too Many Requests`. These responses come from CloudFront, so they don't reach the
load balancer or trigger the 4xx alarm. WAF only logs requests it blocked or counted, to the
`aws-waf-logs-hs-<environment>` log group in **us-east-1**. To see them:

1. In the AWS console, switch to **us-east-1** and open **CloudWatch → Logs Insights**.
2. Select the `aws-waf-logs-hs-<environment>` log group and run this query:
   ```
   fields @timestamp, terminatingRuleId, httpRequest.clientIp, httpRequest.httpMethod, httpRequest.uri
   | filter action = "BLOCK"
   | sort @timestamp desc
   ```
   `terminatingRuleId` shows which rule matched: `known-bad-inputs` and `common` are the managed rules,
   `account-rate-limit` is the account rate limit and `general-rate-limit` is the general rate limit.
   `httpRequest.clientIp` identifies the client.
3. If a legitimate client is being throttled, raise the matching rate limit variable and run the plan and apply
   workflow.

When **WAF_THROTTLE_ENABLED**, **WAF_AUTH_THROTTLE_ENABLED** or **WAF_RULES_ENABLED** is `false`, the matching rules
count requests without blocking anything. To see those requests, look for rules in `nonTerminatingMatchingRules`
instead:

```
fields @timestamp, httpRequest.clientIp, httpRequest.uri, nonTerminatingMatchingRules.0.ruleId
| filter action = "ALLOW" and ispresent(nonTerminatingMatchingRules.0.ruleId)
| sort @timestamp desc
```

A few rules in AWS's common rule set always count instead of blocking, because they would block normal HydroServer
traffic: request bodies over 8 KB (`SizeRestrictions_BODY`), long query strings (`SizeRestrictions_QUERYSTRING`),
requests without a User-Agent (`NoUserAgent_HEADER`), and script-like text in request bodies
(`CrossSiteScripting_BODY`). They're listed in `waf_common_rule_count_overrides` in `terraform/routing.tf`.

## Stage Data to a HydroServer Deployment

1. Add a variable called **SOURCE_ENVIRONMENT** to the target environment's GitHub environment, with the source
   environment name as its value. The source environment must be in the same AWS account. This isn't needed when
   restoring a specific snapshot (see below).
2. Ensure **PREVENT_DATA_DELETION** in the target environment is set to `false`. The workflow will not run otherwise.
3. Run the *Stage HydroServer Data from Source Environment* workflow. Select the target environment, then type its
   name again in the confirmation field. The workflow stops if the two don't match.  
   *Note*: This workflow will replace all existing data in the target deployment. The source deployment must have at
   least one RDS backup.

RDS can't restore a backup into an existing database, so the workflow replaces the target's database with a new one
restored from the source's latest backup. It keeps the same name and address, and Terraform sets the target's own
password on it, so HydroServer reconnects without configuration changes. The target is unavailable while the database
is replaced (usually 10–20 minutes), and the workflow restarts the web, worker, and scheduler services afterward. The
replacement is applied directly, without the plan and review steps.

To restore a specific RDS snapshot instead, enter its name in *snapshot_identifier*. **SOURCE_ENVIRONMENT** isn't
needed, and media files aren't copied. The snapshot must be `available`, in the same account and region, and named
`hs-*`. It must also match what HydroServer expects: master user `hsdbadmin`, database `hydroserver`, encrypted, and
the same PostgreSQL major version as **RDS_ENGINE_VERSION**.

## Teardown a HydroServer Deployment

1. Ensure **PREVENT_DATA_DELETION** and **PREVENT_SERVICE_DELETION** in the GitHub environment are set to `false`,
   then plan and apply so deletion protection is turned off.
2. Run the *Teardown HydroServer Deployment* workflow. Select the environment, then type its name again in the
   confirmation field. The workflow stops if the two don't match. CloudFront takes several minutes to disable and
   delete, so a teardown usually takes 15–30 minutes.

The apply, teardown, and stage data workflows can't run at the same time for the same environment. A second run waits
until the first one finishes. Only one run can wait at a time: starting a third run cancels the one that's waiting.

## Upgrade Terraform or Provider Versions

The Terraform version is pinned in the apply, teardown, stage data, and validate workflows (`terraform_version`), and
provider versions are locked in `terraform/.terraform.lock.hcl`. Workflows only use the versions in the lock file.

1. Change `terraform_version` in all four workflows, or the provider constraints in `terraform/main.tf`.
2. From the `terraform` directory, run `terraform init -backend=false -upgrade` to select the new provider versions,
   then `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64` so the lock file has checksums for the
   GitHub Actions runners and macOS.
3. Run the *Apply HydroServer Deployment* workflow on a dev environment and confirm the plan shows no unexpected
   changes before deploying elsewhere.

## Test Changes to the Terraform Configuration

The *Validate Terraform* workflow runs on every pull request, and on pushes to `main` that change `terraform/`. It
checks formatting with `terraform fmt`, then runs `terraform validate` against the provider versions in the lock file.
It doesn't connect to AWS, so it catches syntax errors, broken references, and invalid arguments, but not missing IAM
permissions or values AWS rejects. To run the same checks locally, from the `terraform` directory:

```
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Run `terraform fmt -recursive` to fix formatting. Test changes on a dev environment too: plan, confirm the plan shows
no unexpected changes, then apply it and verify HydroServer is running before deploying to other environments.

## Required IAM Permissions for the Terraform AWS Role

[`iam/terraform-deployer-policy.json`](iam/terraform-deployer-policy.json) lists the permissions the deployer role
needs. Most are limited to resources whose names start with `hs-`, so the role can't change other workloads in the
same account:

- **IAM**: Terraform creates two roles per environment (`hs-<environment>-ecs-execution` and
  `hs-<environment>-ecs-task`). The policy only lets it create roles named `hs-*`, attach the AWS-managed
  `AmazonECSTaskExecutionRolePolicy` to them, and pass them to ECS. It can also create the service-linked roles ECS,
  Application Auto Scaling, Elastic Load Balancing, RDS, ElastiCache, and CloudFront VPC origins need the first time
  they're used in an account.
- **Scoped to `hs-*` resources**: ECR, ECS, Elastic Load Balancing, RDS, ElastiCache, S3 (`hs-static-*` and
  `hs-media-*`), Secrets Manager, CloudWatch Logs, CloudWatch alarms, SNS, and EventBridge.
- **Not scoped by name**: VPC and security group management, CloudFront, WAF, and Route 53 health checks. These
  resources have generated IDs, so the policy can't limit them by name. Application Auto Scaling and ECS task
  definition registration are also unscoped.
- **Terraform state**: read and write access to **TERRAFORM_BUCKET**.

If the account requires a permissions boundary on new roles, set **IAM_PERMISSIONS_BOUNDARY_ARN** and add a condition
to the policy's `Roles` statement requiring `iam:PermissionsBoundary` to equal that ARN. If you change the Terraform
configuration in your repository, you may need to add permissions to the policy as well.

## Getting Help and Contributing

For help using HydroServer itself, see the [HydroServer documentation](https://hydroserver.org).

Bug reports and improvements to this template are welcome as issues and pull requests in this repository, and are
handled on a best-effort basis. Issues are public, so don't include secrets, AWS account IDs, or other details about
a specific deployment. Questions about a deployment created from this template, or changes made in your own
repository, are your organization's to support. See [About This Template](#about-this-template).

## License

This template is released under the [BSD 3-Clause License](LICENSE).
