# Amazon CloudFront Distribution

## Objective

Deliver static website content globally through a secure
CloudFront distribution.

## Configuration

| Setting | Value |
|---|---|
| Distribution Name | enterprise-cloudfront |
| Origin | Private Amazon S3 Bucket |
| Origin Path | Empty |
| Origin Access | Origin Access Control |
| Viewer Protocol | Redirect HTTP to HTTPS |
| Allowed Methods | GET, HEAD |
| Initial Cache Policy | CachingOptimized |
| Compression | Enabled |
| Default Root Object | index.html |

## Implementation Steps

1. Open the CloudFront console.
2. Create a new distribution.
3. Select the private S3 bucket as the origin.
4. Configure Origin Access Control.
5. Configure HTTP to HTTPS redirection.
6. Select GET and HEAD methods.
7. Enable automatic compression.
8. Set index.html as the default root object.
9. Create the distribution.
10. Wait for deployment to complete.

## Testing

Run the following command:

    curl -I https://YOUR-DISTRIBUTION.cloudfront.net/

Expected response:

    HTTP/1.1 200 OK

## Benefits

- Global content delivery
- Reduced origin requests
- Lower latency
- HTTPS support
- Edge caching
