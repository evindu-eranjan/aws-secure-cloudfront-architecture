# Cloudflare DNS Integration

## Objective

Configure a custom domain for Amazon CloudFront using
Cloudflare as the authoritative DNS provider.

## DNS Configuration

| Setting | Value |
|---|---|
| Domain | evindu.site |
| Subdomain | cdn.evindu.site |
| Record Type | CNAME |
| Name | cdn |
| Target | dxg0hq9b1xtz0.cloudfront.net |
| Proxy Status | DNS Only |
| TTL | Auto |

## Implementation Steps

1. Log in to the Cloudflare dashboard.
2. Select the evindu.site domain.
3. Navigate to DNS Records.
4. Create a CNAME record.
5. Enter cdn as the record name.
6. Enter the CloudFront distribution domain as the target.
7. Set the proxy status to DNS Only.
8. Save the record.
9. Verify public DNS resolution.
10. Test HTTPS connectivity.

## DNS Verification

    nslookup -type=CNAME cdn.evindu.site 8.8.8.8

    nslookup -type=CNAME cdn.evindu.site 1.1.1.1

## HTTPS Verification

    curl -I https://cdn.evindu.site

## Architecture Decision

Cloudflare is used only for DNS resolution.
Amazon CloudFront handles content delivery, caching,
and HTTPS termination.

This avoids unnecessary double CDN caching and
simplifies troubleshooting.

## Certificate Renewal

Keep the ACM DNS validation CNAME record active
to support automatic certificate renewal.

## Verification

Both Google DNS and Cloudflare DNS successfully
resolved the custom domain to the CloudFront distribution.
