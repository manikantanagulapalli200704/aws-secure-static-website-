
# Secure Static Website Hosting on AWS

A cloud-based portfolio website deployed using Amazon S3,
Amazon CloudFront, Origin Access Control (OAC), and AWS WAF.

This project demonstrates secure, scalable, and cost-conscious
static website hosting using AWS cloud services.

## Live Demo

https://diylglflb3mlc.cloudfront.net

## Project Objectives

- Deploy a static website using AWS.
- Keep the S3 bucket private.
- Deliver website content globally using CloudFront.
- Enable secure HTTPS communication.
- Prevent unauthorized public access to S3.
- Implement basic cloud security and cost management.

## Architecture
![AWS Architecture](architecture.png)

```text
          Internet Users
                |
              HTTPS
                |
            AWS WAF
                |
        Amazon CloudFront
                |
     Origin Access Control
                |
        Private Amazon S3
                |
            index.html
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Amazon S3 | Static website storage |
| Amazon CloudFront | Global content delivery and caching |
| Origin Access Control | Secure access to private S3 |
| AWS WAF | Web application protection |
| AWS IAM Identity Center | Administrative access management |
| AWS Budgets | Cost monitoring and alerts |
| HTML | Website structure |
| CSS | Website styling |
| JavaScript | Website functionality |
| GitHub | Source code management |

## Security Features

- S3 Block Public Access enabled.
- Private S3 origin.
- HTTPS communication.
- Automatic HTTP to HTTPS redirection.
- AWS WAF security protections enabled.
- Server-side encryption using SSE-S3.
- MFA enabled for the AWS root account.
- Administrative access through IAM Identity Center.

## Deployment Steps

1. Secure the AWS account using MFA.
2. Configure IAM Identity Center.
3. Create an AWS budget alert.
4. Develop the portfolio website locally.
5. Create a private Amazon S3 bucket.
6. Upload the index.html file.
7. Create an Amazon CloudFront distribution.
8. Grant CloudFront access to the private S3 origin.
9. Enable AWS WAF security protections.
10. Configure index.html as the default root object.
11. Enable HTTP to HTTPS redirection.
12. Test website accessibility and security.

## Testing Results


## Testing Results

| Test | Result |
|---|---|
| CloudFront HTTPS access | Passed |
| HTTP to HTTPS redirection | Passed |
| Direct S3 object access blocked | Passed |
| S3 Block Public Access | Verified |
| Origin Access Control | Verified |
| S3 bucket policy restriction | Verified |



## AWS Configuration

- S3 Region: us-east-1
- CloudFront Plan: Free
- Default Root Object: index.html
- Viewer Protocol Policy: Redirect HTTP to HTTPS
- Origin Type: Private Amazon S3
- AWS WAF: Enabled

## Cost Management

- CloudFront Free plan selected.
- AWS Budget alert configured.
- No paid custom domain purchased.
- AWS usage and billing monitored.

AWS service charges may apply depending on usage.
Budget alerts do not automatically prevent charges.

## Repository Structure

```text
aws-secure-static-website/
├── index.html
└── README.md
```

## Key Learnings


## Project Screenshots

### 1. Live Portfolio Website
![Live Website](screenshots/live-website.webp)

### 2. S3 Block Public Access
![S3 Permissions](screenshots/s3-permissions.webp)

### 3. CloudFront Configuration
![CloudFront Configuration](screenshots/cloudfront-config.webp)

### 4. Origin Access Control
![OAC](screenshots/origin-access-control.webp)

### 5. S3 Bucket Policy
![Bucket Policy](screenshots/bucket-policy.webp)

### 6. Direct S3 Access Denied
![Access Denied](screenshots/access-denied.webp)



## Project Screenshots

- AWS cloud infrastructure fundamentals.
- Secure static website deployment.
- Content Delivery Network concepts.
- S3 bucket permissions and access management.
- Origin Access Control.
- HTTPS and web application security.
- Cloud cost management.
- GitHub project documentation.

## Cleanup

To avoid unnecessary AWS charges when the project is no
longer required:

1. Disable the CloudFront distribution.
2. Delete the distribution after deployment completes.
3. Remove unused associated resources.
4. Empty and delete the S3 bucket.
5. Review AWS billing for remaining resources.

## Future Enhancements

- Custom domain using Amazon Route 53.
- Custom TLS certificate using AWS Certificate Manager.
- Automated deployment using GitHub Actions.
- Infrastructure as Code using Terraform.
- Cloud monitoring and logging.

## Author

**Manikanta**

Aspiring Cloud and DevOps Engineer

This project is part of my hands-on AWS Cloud and
DevOps learning journey.
