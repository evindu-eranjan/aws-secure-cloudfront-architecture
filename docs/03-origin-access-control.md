# CloudFront Origin Access Control

## Objective

Allow CloudFront to securely retrieve objects from a private
Amazon S3 bucket without enabling public bucket access.

## Implementation Steps

1. Open the CloudFront distribution.
2. Navigate to the Origins tab.
3. Select the S3 origin and click Edit.
4. Select Origin Access Control settings.
5. Create or select an existing OAC.
6. Configure signing behavior as Always sign requests.
7. Save the origin configuration.
8. Copy the recommended S3 bucket policy.
9. Open the S3 bucket Permissions tab.
10. Apply the distribution-specific bucket policy.
11. Keep Block Public Access enabled.

## Bucket Policy Requirements

- Principal: cloudfront.amazonaws.com
- Action: s3:GetObject
- Resource: S3 bucket objects
- Condition: AWS:SourceArn
- SourceArn: Authorized CloudFront distribution ARN

## Security Benefits

- Prevents anonymous direct S3 access.
- Restricts access to the authorized CloudFront distribution.
- Uses AWS Signature Version 4 signed origin requests.
- Supports HTTPS communication with the S3 origin.

## Expected Testing Results

CloudFront URL:

    HTTP 200 OK

Anonymous direct S3 object URL:

    HTTP 403 Access Denied

## Verification Note

CloudFront content delivery was verified during the lab.
The final bucket policy and anonymous S3 denial response
should be independently checked before production use.
