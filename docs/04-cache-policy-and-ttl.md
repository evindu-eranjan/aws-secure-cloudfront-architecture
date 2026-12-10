# CloudFront Cache Policy and TTL

## Objective

Optimize content delivery and reduce requests to the S3
origin using CloudFront edge caching.

## Cache Hit and Cache Miss

- Cache Hit: Content is served from the CloudFront cache.
- Cache Miss: Content is not available in the relevant cache
  and must be retrieved from an upstream cache or origin.

## Custom Cache Policy

| Setting | Value |
|---|---|
| Policy Name | enterprise-cache-policy |
| Minimum TTL | 0 seconds |
| Default TTL | 60 seconds |
| Maximum TTL | 300 seconds |
| Headers | None |
| Query Strings | None |
| Cookies | None |
| Gzip | Enabled |
| Brotli | Enabled |

## Implementation Steps

1. Open the CloudFront console.
2. Navigate to Policies.
3. Select Cache Policies.
4. Create a custom cache policy.
5. Configure TTL and cache key settings.
6. Open the CloudFront distribution.
7. Navigate to Behaviors.
8. Edit the default cache behavior.
9. Attach the custom cache policy.
10. Save changes and wait for deployment.

## Testing

    curl -I https://cdn.evindu.site/

Run the command multiple times and observe the headers.

## Important Response Headers

| Header | Purpose |
|---|---|
| X-Cache | Indicates cache hit or miss |
| Age | Cached response age in seconds |
| X-Amz-Cf-Pop | CloudFront point of presence |
| X-Amz-Cf-Id | Unique CloudFront request identifier |

## Benefits

- Reduced origin requests
- Improved website performance
- Lower response latency
- Reduced origin workload

## Verification Note

A CloudFront cache hit was observed during testing.
The exact custom TTL configuration requires further verification.
Origin cache headers may affect the effective TTL.
