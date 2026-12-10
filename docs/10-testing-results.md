# Architecture Testing Results

## Testing Objectives

- Verify CloudFront content delivery.
- Verify custom domain DNS resolution.
- Verify HTTPS connectivity.
- Observe CloudFront caching behavior.
- Validate private S3 origin security.

## Test Results

| Test | Result | Status |
|---|---|---|
| CloudFront content delivery | HTTP 200 OK | Passed |
| Custom domain CNAME | Correct CloudFront target | Passed |
| Google DNS resolution | Successful | Passed |
| Cloudflare DNS resolution | Successful | Passed |
| CloudFront IPv4 resolution | Successful | Passed |
| HTTPS certificate validation | Successful | Passed |
| CloudFront cache hit | Hit from cloudfront | Passed |
| S3 server-side encryption | AES256 | Observed |
| Local DNS troubleshooting | Access restored | User confirmed |
| Direct anonymous S3 access | Expected HTTP 403 | Not verified |
| Custom cache TTL | Configured lab design | Not fully verified |
| Cache invalidation | Procedure covered | Not fully verified |
| Path-based cache behaviors | Procedure covered | Not fully verified |

## Actual HTTP Response

    HTTP/1.1 200 OK
    Content-Type: text/html
    Server: AmazonS3
    x-amz-server-side-encryption: AES256
    X-Cache: Hit from cloudfront
    X-Amz-Cf-Pop: BOM54-P2
    Age: 113

## Testing Tools

- curl
- nslookup
- Windows Command Prompt
- Web browser
- AWS Management Console
- Cloudflare Dashboard

## Conclusion

The captured response confirms successful HTTPS content
delivery through Amazon CloudFront.

Public DNS resolution and CloudFront caching were also
successfully demonstrated.

Additional security and cache configuration verification
is recommended before using this architecture in production.
