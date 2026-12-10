# Amazon S3 Origin Setup

## Objective

Create a private S3 bucket to store static website content
and serve it securely through Amazon CloudFront.

## Configuration

| Setting | Value |
|---|---|
| Bucket Name | evindu-cloudfront-origin-001 |
| Region | ap-southeast-1 |
| Bucket Type | General Purpose |
| Object Ownership | Bucket Owner Enforced |
| Block Public Access | Enabled |
| Versioning | Enabled |
| Encryption | SSE-S3 |
| Static Website Hosting | Disabled |

## Implementation Steps

1. Open the Amazon S3 console.
2. Select the Singapore region.
3. Create a general-purpose S3 bucket.
4. Enable Block Public Access.
5. Enable bucket versioning.
6. Configure server-side encryption.
7. Create the bucket.
8. Upload index.html to the bucket root.
9. Upload the images and css directories.

## Security Considerations

- Do not make the bucket public.
- Do not enable static website hosting.
- Use the S3 REST endpoint as the CloudFront origin.
- Grant CloudFront access through Origin Access Control.

## Expected Result

Anonymous users cannot directly retrieve private S3 objects.
CloudFront can retrieve objects through authorized OAC requests.
