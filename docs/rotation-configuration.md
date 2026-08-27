# Rotation Configuration — prod/db/postgres

## Secret
- Name: `prod/db/postgres`
- Fields: `engine`, `username`, `password`, `host`, `port`, `dbname` (the exact schema required by AWS's PostgreSQL rotation Lambda — note `dbname`, not `database`)

## Rotation strategy
Single-user rotation via AWS's prebuilt SAR application:
`SecretsManagerRDSPostgreSQLRotationSingleUser`

- Function name: `lab5-rotation-fn`
- Deployed via CloudFormation stack `lab5-rotation` (SAM template, `CAPABILITY_IAM` + `CAPABILITY_AUTO_EXPAND`)
- Deployed inside the lab's VPC (`lab5-vpc`), attached to both private subnets and its own security group (`lab5-lambda-sg`)
- Reaches the Secrets Manager API via a VPC interface endpoint rather than a NAT gateway, since a NAT gateway would cost roughly double the rest of the lab for traffic this function never actually needs to send to the wider internet

## Schedule
`AutomaticallyAfterDays=30`, set via:

aws secretsmanager rotate-secret --secret-id prod/db/postgres
--rotation-lambda-arn <ROTATION_LAMBDA_ARN>
--rotation-rules AutomaticallyAfterDays=30

## Rotation lifecycle (as implemented by AWS's Lambda)
1. **createSecret** — generates a new password, stores it as a new secret version labeled `AWSPENDING`
2. **setSecret** — applies that new password to the live RDS instance (`ALTER USER`)
3. **testSecret** — opens a real connection to the database using the `AWSPENDING` credentials to confirm they work
4. **finishSecret** — relabels `AWSPENDING` as `AWSCURRENT`; the previous version becomes `AWSPREVIOUS` as a one-step rollback fallback

If `testSecret` fails, rotation halts and the application keeps using the still-valid current password — nothing breaks mid-rotation.

## Verified working
- Enabling rotation triggered an immediate first rotation automatically (visible as the "Last rotated" timestamp on the Rotation tab, matching the moment `rotate-secret` was called)

- A second, manual rotation was triggered on-demand (`rotate-secret` re-invoked) after the plaintext password was inadvertently exposed outside the secure channel, to invalidate the exposed value immediately rather than waiting on the 30-day schedule

- Application (`app.py`) confirmed to retrieve the current credentials correctly after rotation, without any code change — it always fetches fresh from Secrets Manager rather than caching or hardcoding a value
