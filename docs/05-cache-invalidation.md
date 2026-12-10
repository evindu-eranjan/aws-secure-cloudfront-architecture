# CloudFront Cache Invalidation

## Objective

Remove outdated cached content without waiting for
the configured TTL to expire.

## Implementation Steps

1. Open the local website project.
2. Edit index.html.
3. Change the website version from 1.0 to 2.0.
4. Upload the updated file to the S3 bucket.
5. Check the current CloudFront response.
6. Open the CloudFront distribution.
7. Navigate to Invalidations.
8. Select Create invalidation.
9. Enter the required object paths.
10. Wait until the invalidation status is Completed.
11. Verify the updated website.

## Invalidation Paths

| Path | Purpose |
|---|---|
| / | Root page |
| /index.html | Specific HTML file |
| /images/* | All image objects |
| /css/* | All CSS objects |
| /* | All cached content |

## Testing

    curl -s https://cdn.evindu.site/ | grep "Website Version"

Expected result:

    Website Version: 2.0

## Production Best Practices

- Invalidate only modified files when possible.
- Avoid unnecessary full-distribution invalidations.
- Use versioned filenames for static assets.
- Monitor invalidation usage and associated costs.

## Important Note

Invalidation removes cached copies from CloudFront.
It does not delete original objects from Amazon S3.

The invalidation procedure was covered during the lab,
but its final execution results were not independently verified.
