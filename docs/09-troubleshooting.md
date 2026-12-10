# CloudFront DNS Troubleshooting

## Incident Summary

After configuring the CloudFront custom domain,
the website could not be accessed through the local
Windows network DNS resolver.

## Observed Error

    C:\Users\User>curl -I https://cdn.evindu.site
    curl: (6) Could not resolve host: cdn.evindu.site

## Initial Investigation

The following components were investigated:

- Cloudflare DNS record configuration
- DNS propagation
- Local DNS resolver
- Windows DNS cache
- CloudFront custom domain configuration
- ACM TLS certificate

## Step 1 - Verify Public DNS

Google DNS:

    nslookup -type=CNAME cdn.evindu.site 8.8.8.8

Cloudflare DNS:

    nslookup -type=CNAME cdn.evindu.site 1.1.1.1

Both returned:

    cdn.evindu.site canonical name =
    dxg0hq9b1xtz0.cloudfront.net

This confirmed that the public CNAME record was resolving.

## Step 2 - Verify IPv4 Resolution

    nslookup -type=A cdn.evindu.site 8.8.8.8

Observed addresses:

    18.239.111.99
    18.239.111.111
    18.239.111.7
    18.239.111.24

These were the CloudFront addresses returned during
the investigation. CloudFront IP addresses can change.

## Step 3 - Clear Windows DNS Cache

    ipconfig /flushdns

The DNS cache was successfully cleared.

However, the custom domain still failed to resolve
through the default network DNS resolver.

## Step 4 - Bypass DNS Resolution

    curl -I --resolve cdn.evindu.site:443:18.239.111.99 https://cdn.evindu.site

This command bypassed normal DNS resolution while
preserving the HTTPS hostname and certificate validation.

## Actual Response

    HTTP/1.1 200 OK
    Content-Type: text/html
    Server: AmazonS3
    X-Cache: Hit from cloudfront
    X-Amz-Cf-Pop: BOM54-P2
    Age: 113

## Diagnosis

The evidence isolated the failure to the local
or default network DNS resolution path.

Public DNS resolution and CloudFront HTTPS
connectivity were working correctly.

The exact underlying reason for the default
resolver failure was not established.

## Remediation Procedure

The following DNS settings were recommended
for the active Windows network adapter.

IPv4 DNS:

    Primary:   8.8.8.8
    Secondary: 8.8.4.4

IPv6 DNS:

    Primary:   2001:4860:4860::8888
    Secondary: 2001:4860:4860::8844

After applying the appropriate DNS settings:

    ipconfig /flushdns

    nslookup cdn.evindu.site

    curl -I https://cdn.evindu.site

## Resolution Status

Normal website access was reported as restored.

The successful DNS-bypass HTTPS response was captured,
but the final normal DNS response was not recorded.

## Lessons Learned

- Troubleshoot DNS before modifying application settings.
- Compare local DNS with public DNS resolvers.
- Verify CNAME and A records independently.
- Use curl --resolve to isolate DNS-related failures.
- Preserve TLS certificate validation during testing.
- Avoid unnecessary AWS infrastructure changes.
- Record actual evidence before declaring a root cause.
