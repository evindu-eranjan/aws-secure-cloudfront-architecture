# AWS Secure CloudFront Architecture

## Project Overview

This project demonstrates a secure global content delivery
architecture using Amazon CloudFront, a private Amazon S3
origin, AWS Certificate Manager (ACM), and Cloudflare DNS.

The architecture is designed to deliver static website content
through HTTPS while preventing unauthorized public access
to the S3 origin.

## Architecture Diagram

![AWS Secure CloudFront Architecture](architecture/architecture.svg)


```mermaid
flowchart TD
    U[Global Users]
    DNS[Cloudflare DNS]
    CF[Amazon CloudFront]
    ACM[AWS Certificate Manager]
    OAC[Origin Access Control]
    S3[Private Amazon S3 Bucket]

    U -. DNS Resolution .-> DNS
    DNS -. CNAME Response .-> U
    U -->|HTTPS| CF
    ACM -. TLS Certificate .-> CF
    CF -->|Signed HTTPS Requests| OAC
    OAC --> S3
```

## Project Objectives

- Implement a secure content delivery network.
- Configure a private Amazon S3 origin.
- Implement Origin Access Control.
- Prevent unauthorized direct S3 access.
- Configure CloudFront caching and TTL.
- Perform cache invalidation.
- Configure a custom domain with HTTPS.
- Integrate Cloudflare DNS.
- Troubleshoot DNS resolution issues.

## Technologies Used

| Technology | Purpose |
|---|---|
| Amazon CloudFront | Global content delivery and caching |
| Amazon S3 | Private static content storage |
| AWS ACM | SSL/TLS certificate management |
| Cloudflare DNS | Custom domain resolution |
| Origin Access Control | Secure S3 origin access |
| HTML and CSS | Static website |
| Git and GitHub | Version control and documentation |
| curl and nslookup | Testing and troubleshooting |

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| S3 Region | ap-southeast-1 (Singapore) |
| ACM Region | us-east-1 (N. Virginia) |
| Origin Type | Private S3 REST endpoint |
| Public Access | Blocked |
| Encryption | SSE-S3 |
| Origin Authentication | Origin Access Control |
| Viewer Protocol | Redirect HTTP to HTTPS |
| Custom Domain | cdn.evindu.site |
| DNS Provider | Cloudflare |
| DNS Proxy | DNS Only |

## Implementation Steps

1. Create a private Amazon S3 bucket.
2. Configure a CloudFront distribution.
3. Configure Origin Access Control.
4. Apply a restricted S3 bucket policy.
5. Upload static website files.
6. Test CloudFront and direct S3 access.
7. Explore cache hits and cache misses.
8. Configure custom cache policies and TTL.
9. Perform cache invalidation.
10. Request an ACM public certificate.
11. Validate domain ownership using Cloudflare DNS.
12. Configure the CloudFront custom domain.
13. Troubleshoot DNS resolution.
14. Explore path-based cache behaviors.

## Cache Behavior Design

| Path Pattern | Default TTL |
|---|---|
| Default (*) | 60 seconds |
| /images/* | 86400 seconds |
| /css/* | 3600 seconds |

These values represent the intended lab configuration.
Effective TTL depends on origin cache headers and policy settings.

## Security Features

- Private S3 origin with Block Public Access.
- Origin Access Control using signed requests.
- Distribution-specific S3 bucket policy.
- HTTPS communication.
- ACM-managed public certificate.
- Server-side encryption for stored objects.
- Restricted origin access using AWS:SourceArn.

## Troubleshooting Experience

During implementation, the custom domain failed to resolve
through the local network DNS resolver.

### Observed Error

    curl: (6) Could not resolve host: cdn.evindu.site

### Troubleshooting Process

- Verified the Cloudflare CNAME record.
- Tested Google DNS and Cloudflare DNS.
- Verified CloudFront IPv4 address resolution.
- Flushed the Windows DNS resolver cache.
- Bypassed DNS resolution using curl --resolve.
- Identified the local DNS resolver as the failing component.
- Applied DNS troubleshooting steps and restored access.

### Verified Response

    HTTP/1.1 200 OK
    Server: AmazonS3
    X-Cache: Hit from cloudfront
    X-Amz-Cf-Pop: BOM54-P2
    Age: 113

This confirmed successful HTTPS access through CloudFront
and delivery of cached content.

## Project Documentation

Detailed implementation guides will be available in the
docs directory.

## Skills Demonstrated

- AWS Cloud Architecture
- Content Delivery Networks
- Cloud Security
- DNS Management
- SSL/TLS Configuration
- Cache Management
- Network Troubleshooting
- Infrastructure Documentation
- Git Version Control

## Future Enhancements

- AWS WAF integration
- CloudFront Functions
- Lambda@Edge
- Origin failover
- Custom error pages
- CloudWatch monitoring
- CloudFront access logging
- Infrastructure as Code using Terraform

## Project Status

Core CloudFront and custom-domain HTTPS functionality verified.

This is a hands-on cloud engineering lab.
Some cache policy, invalidation, and path-based behavior
configurations require further verification.

## Author

Evindu

Aspiring Cloud Engineer

GitHub: https://github.com/evindu-eranjan
