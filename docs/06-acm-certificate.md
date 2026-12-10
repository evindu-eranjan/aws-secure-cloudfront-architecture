# AWS Certificate Manager

## Objective

Enable secure HTTPS communication between users
and the CloudFront distribution using a custom domain.

## Certificate Configuration

| Setting | Value |
|---|---|
| Region | us-east-1 |
| Domain Name | cdn.evindu.site |
| Certificate Type | Public |
| Validation Method | DNS |
| Key Algorithm | RSA 2048 |
| Certificate Export | Disabled |

## Implementation Steps

1. Open AWS Certificate Manager.
2. Select the US East (N. Virginia) region.
3. Request a public certificate.
4. Enter the custom domain name.
5. Select DNS validation.
6. Select RSA 2048.
7. Submit the certificate request.
8. Copy the DNS validation CNAME name and value.
9. Open the Cloudflare DNS dashboard.
10. Create the ACM validation CNAME record.
11. Set the proxy status to DNS Only.
12. Wait until the certificate status becomes Issued.

## CloudFront Integration

1. Open the CloudFront distribution.
2. Navigate to General settings.
3. Edit the distribution configuration.
4. Add cdn.evindu.site as an alternate domain name.
5. Select the ACM certificate.
6. Configure a supported TLS security policy.
7. Save changes.
8. Wait for deployment to complete.

## HTTPS Testing

    curl -I https://cdn.evindu.site

Expected response:

    HTTP/1.1 200 OK

## Security Considerations

- CloudFront requires its ACM viewer certificate in us-east-1.
- Keep the DNS validation record for certificate renewal.
- Redirect HTTP requests to HTTPS.
- Use a modern TLS security policy.
- Do not publish unnecessary account-specific validation details.

## Cost Considerations

Non-exportable ACM public certificates used with
CloudFront do not incur an additional certificate charge.
CloudFront and S3 usage charges may still apply.

## Verification

HTTPS connectivity was successfully verified using
curl --resolve during DNS troubleshooting.
