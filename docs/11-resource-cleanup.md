# AWS Resource Cleanup

## Objective

Remove unused lab resources to avoid unnecessary
AWS charges.

## Step 1 - Remove Custom Domain DNS

1. Open the Cloudflare dashboard.
2. Select the evindu.site domain.
3. Remove the cdn CNAME record if the website is retired.
4. Preserve unrelated DNS records.

## Step 2 - Delete CloudFront Distribution

1. Open the CloudFront console.
2. Select enterprise-cloudfront.
3. Disable the distribution.
4. Wait for the configuration change to deploy.
5. Delete the distribution.

## Step 3 - Delete Origin Access Control

1. Navigate to CloudFront origin access settings.
2. Select the lab OAC.
3. Confirm that no other distributions use it.
4. Delete the unused OAC.

## Step 4 - Delete Custom Cache Policies

Delete the following policies if they exist and are unused:

- enterprise-cache-policy
- enterprise-images-cache-policy
- enterprise-css-cache-policy

## Step 5 - Delete ACM Certificate

1. Open AWS Certificate Manager.
2. Select the us-east-1 region.
3. Select the certificate for cdn.evindu.site.
4. Confirm that it is no longer associated with CloudFront.
5. Delete the unused certificate.
6. Remove its DNS validation record if no longer required.

## Step 6 - Delete S3 Bucket

1. Open the Amazon S3 console.
2. Select evindu-cloudfront-origin-001.
3. Empty the bucket.
4. Remove all object versions and delete markers.
5. Delete the bucket.

## Step 7 - Verify Billing

1. Open AWS Billing and Cost Management.
2. Review CloudFront and S3 usage.
3. Check for remaining unused resources.
4. Monitor subsequent billing updates.

## Cleanup Checklist

- [ ] Custom domain DNS record removed
- [ ] CloudFront distribution deleted
- [ ] Unused Origin Access Control deleted
- [ ] Unused cache policies deleted
- [ ] Unused ACM certificate deleted
- [ ] Unused certificate validation record removed
- [ ] S3 objects and versions deleted
- [ ] S3 bucket deleted
- [ ] AWS billing reviewed

## Important

Do not delete resources associated with other projects,
including the existing portfolio.evindu.site website.

Resource cleanup is optional if the CloudFront website
must remain online.

Cleanup completion has not been verified.
