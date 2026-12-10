# CloudFront Path-Based Cache Behaviors

## Objective

Apply different caching strategies to different
types of static website content.

## Cache Policy Design

| Setting | HTML | Images | CSS |
|---|---|---|---|
| Minimum TTL | 0 | 0 | 0 |
| Default TTL | 60 | 86400 | 3600 |
| Maximum TTL | 300 | 604800 | 86400 |
| Headers | None | None | None |
| Cookies | None | None | None |
| Query Strings | None | None | None |
| Gzip | Enabled | Enabled | Enabled |
| Brotli | Enabled | Enabled | Enabled |

All TTL values are measured in seconds.

## Cache Behavior Configuration

| Path Pattern | Cache Policy |
|---|---|
| /images/* | enterprise-images-cache-policy |
| /css/* | enterprise-css-cache-policy |
| Default (*) | enterprise-cache-policy |

## Implementation Steps

1. Create a custom cache policy for images.
2. Configure the default TTL to 86400 seconds.
3. Create a custom cache policy for CSS.
4. Configure the default TTL to 3600 seconds.
5. Open the CloudFront distribution.
6. Navigate to Behaviors.
7. Create a behavior for /images/*.
8. Attach the image cache policy.
9. Create a behavior for /css/*.
10. Attach the CSS cache policy.
11. Select the existing private S3 origin.
12. Configure HTTP to HTTPS redirection.
13. Allow GET and HEAD requests.
14. Enable automatic compression.
15. Save changes and wait for deployment.

## Request Routing

CloudFront evaluates cache behaviors in order.
The first matching path pattern determines the
behavior applied to the request.

Requests that do not match a specific path pattern
use the default behavior.

## Testing

    curl -I https://cdn.evindu.site/images/logo.svg

    curl -I https://cdn.evindu.site/css/style.css

    curl -I https://cdn.evindu.site/index.html

Repeat the requests and inspect X-Cache and Age headers.

## Benefits

- Content-specific caching strategies
- Reduced S3 origin requests
- Improved static asset delivery
- Flexible cache management

## Verification Note

The website assets were created and uploaded during the lab.
The cache behavior configuration was covered, but the final
deployment and effective TTL values were not fully verified.

These TTL values represent the intended lab design,
not a universal production recommendation.
