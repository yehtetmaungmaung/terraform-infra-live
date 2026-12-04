# Amazon Inspector findings and SBOM export

This Lambda requests findings reports and SBOM exports in a management account
and other AWS accounts. Amazon Inspector writes the exports to a shared S3
bucket encrypted with a customer-managed KMS key.

The examples use the `ap-southeast-1` Region and the
`InspectorExportLambdaRole` role name. Replace every `<...>` token in the
policies, `.env`, and `lambda.py` with the actual value before applying or
deploying them:

| Placeholder | Replace with |
| --- | --- |
| `<MANAGEMENT_ACCOUNT_ID>` | 12-digit AWS account ID that owns the Lambda, bucket, and KMS key |
| `<TARGET_ACCOUNT_ID>` | 12-digit app account ID to export from; add one entry per additional account |
| `<REPORT_BUCKET>` | Actual shared S3 bucket name |
| `<KMS_KEY_ID>` | KMS key ID (not the full ARN) |

For example, the bucket name may follow the pattern
`mgmt-share-bucket-<MANAGEMENT_ACCOUNT_ID>-ap-southeast-1-an`. IAM and resource
policies containing placeholders are templates, not ready-to-apply policies.

## Setup steps

### 1. Create the shared S3 bucket and KMS key

In the management account and `ap-southeast-1`:

1. Create the S3 bucket, then replace `<REPORT_BUCKET>` in
   `s3-bucket-policy.json`, `management-role-policy-01.json`, and
   `target-role-policy.json`.
2. Create or select a customer-managed **symmetric** KMS key in
   `ap-southeast-1`. Replace `<KMS_KEY_ID>` and
   `<MANAGEMENT_ACCOUNT_ID>` in the key ARN in the two IAM policy files.
3. Replace the account ID placeholders in `kms-key-policy.json`. Apply that
   policy to the key, preserving the key administrator/root permissions that
   your account requires.
4. Replace the placeholders in `s3-bucket-policy.json` and attach the policy
   to the bucket, merging it with any existing bucket policy.

The S3 policy permits Inspector to write exports for the listed accounts and
allows the target account to list and read objects under
`inspector-findings-export/`. The KMS key policy permits Inspector to use the
key for those exports and delegates decrypt access to the target account;
`target-role-policy.json` supplies the target role's corresponding identity
permissions.

### 2. Create the target role in each app account

In every account other than the management account:

1. Create an IAM role named `InspectorExportLambdaRole`.
2. Replace `<MANAGEMENT_ACCOUNT_ID>` in `target-role-trust-policy.json` and set
   it as the role's trust policy. It allows the management account's
   `InspectorExportLambdaRole` to assume this target role.
3. Replace `<REPORT_BUCKET>`, `<MANAGEMENT_ACCOUNT_ID>`, and `<KMS_KEY_ID>` in
   `target-role-policy.json`, then attach it to the role. It includes the
   Inspector API permissions required to request and check exports, along
   with S3 read and KMS decrypt permissions for the shared reports.

Use the same role name in each target account. For additional app accounts,
repeat this step with that account's ID and add its entry to `lambda.py`, the
management assume-role policy, the S3 policy, and the KMS policy.

### 3. Create the Lambda execution role in the management account

In the management account, create an IAM role also named
`InspectorExportLambdaRole`:

1. Set `management-role-trust-policy.json` as its trust policy. This permits
   the Lambda service to assume the role.
2. Attach the AWS managed policy `AWSLambdaBasicExecutionRole` for CloudWatch
   Logs.
3. Replace the placeholders in `management-role-policy-01.json` and attach it.
   This grants the management-account Inspector API and shared-report access.
4. Replace `<TARGET_ACCOUNT_ID>` in `management-role-policy-02.json` and attach
   it. This grants `sts:AssumeRole` on the target account's
   `InspectorExportLambdaRole`. Add one resource ARN for each target account.

The Lambda uses this execution role directly for the management account and
assumes the same-named role in each target account.

### 4. Configure and deploy the Lambda

Deploy `lambda.py` as a Python Lambda function with handler
`lambda.lambda_handler`. The Lambda execution role must be the management role
created in step 3. Set the function timeout to **5 minutes (300 seconds)**.

Set these Lambda environment variables:

| Variable | Value |
| --- | --- |
| `INSPECTOR_REGION` | `ap-southeast-1` |
| `KMS_KEY_ARN` | `arn:aws:kms:ap-southeast-1:<MANAGEMENT_ACCOUNT_ID>:key/<KMS_KEY_ID>` |
| `REPORT_BUCKET` | The shared bucket name |
| `REPORT_PREFIX` | `inspector-findings-export` |
| `TARGET_ROLE_NAME` | `InspectorExportLambdaRole` |
| `SBOM_FORMAT` | Optional: `CYCLONEDX_1_4` (default) or `SPDX_2_3` |

Replace the account IDs in the `accounts` dictionary in `lambda.py`. Include
the management account and every target account, with a folder label for each.
The IDs must match those used in the IAM, bucket, and KMS policies. For a ZIP
deployment, package `lambda.py` and set the handler to `lambda.lambda_handler`;
the Lambda Python runtime supplies boto3. The included Dockerfile can also be
used to build a Lambda container image.

The `.env` file contains the same runtime settings as a local template.
Replace its placeholders before using it with `compose.yaml`.

### 5. Invoke and check exports

An empty event requests both findings and SBOM exports for every configured
account. To request only one type:

```json
{"report_type": "findings"}
```

```json
{"report_type": "sboms"}
```

The response includes a `report_id` and `source_account` for each request.
Exports are asynchronous; a successful request means Inspector accepted it,
not that the object is already in S3. Check an export's status with:

```json
{
  "action": "status",
  "report_id": "<REPORT_ID>",
  "account_id": "<TARGET_ACCOUNT_ID>",
  "report_type": "sboms"
}
```

For findings, use `"report_type": "findings"` or omit `report_type`. Findings
status uses `GetFindingsReportStatus`; SBOM status uses `GetSbomExport`.
Export objects are written under:

```text
s3://<REPORT_BUCKET>/<REPORT_PREFIX>/<findings|sboms>/<yy-mm-dd>/<account-name>/
```

## Development

Create a virtual environment and install the local dependency:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m py_compile lambda.py
```

On Windows, activate the environment with `.venv\Scripts\activate`.

## Notes

- The Lambda currently requests active findings in CSV format.
- Amazon Inspector must be enabled in `ap-southeast-1` and have supported
  resources under active coverage in each configured account.
- Inspector allows only one findings report in progress per account. Check the
  status of an existing report before retrying a rejected request.
- The bucket, KMS key, and Inspector exports must use the same Region.
- LocalStack can help test supporting services such as STS, S3, and KMS, but
  use AWS to verify actual Inspector findings and SBOM exports.

## AWS references

- [Exporting Amazon Inspector findings reports](https://docs.aws.amazon.com/inspector/latest/user/findings-managing-exporting-reports.html)
- [Exporting SBOMs with Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/sbom-export.html)
- [CreateFindingsReport API](https://docs.aws.amazon.com/inspector/v2/APIReference/API_CreateFindingsReport.html)
- [CreateSbomExport API](https://docs.aws.amazon.com/inspector/v2/APIReference/API_CreateSbomExport.html)
