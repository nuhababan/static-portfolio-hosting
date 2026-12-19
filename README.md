# AWS Static Portfolio Website Hosting
## 🌐 Live Website

**Visit my portfolio:** https://d4t3b1fxejcld.cloudfront.net
## Project Overview
This project demonstrates how to host a static portfolio website using Amazon Web Services (AWS). The website is stored in a private Amazon S3 bucket and delivered globally through Amazon CloudFront.

The project focuses on secure static website hosting, content delivery, access management and basic cloud infrastructure.

## Architecture

**Visitor → Amazon CloudFront → Origin Access Control (OAC) → Private Amazon S3 Bucket**

## AWS Services Used

- **Amazon S3:** Stores the HTML, CSS and JavaScript website files.
- **Amazon CloudFront:** Distributes website content to visitors through edge locations.
- **Origin Access Control (OAC):** Allows CloudFront to access the private S3 bucket securely.
- **AWS IAM:** Supports identity and access management.
- **AWS Billing and Budgets:** Used for cost monitoring.

## Project Implementation

1. Created an Amazon S3 bucket in the Mumbai region (`ap-south-1`).
2. Uploaded the website files: HTML, CSS and JavaScript.
3. Kept S3 Block Public Access enabled.
4. Created an Amazon CloudFront distribution.
5. Configured Origin Access Control (OAC).
6. Connected CloudFront to the private S3 bucket.
7. Configured HTTPS delivery and `index.html` as the default root object.
8. Created a custom error page (`error.html`).
9. Configured CloudFront custom error responses.

## Security Measures

- Kept the S3 bucket private.
- Used CloudFront Origin Access Control.
- Avoided direct public access to S3 objects.
- Used HTTPS for website delivery.
- Avoided unnecessary security services and additional costs.

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Amazon S3
- Amazon CloudFront
- AWS IAM
- JSON (AWS policies)

## Project Outcome

Successfully deployed a static portfolio website using Amazon S3 and Amazon CloudFront.

This project provided hands-on experience with AWS storage, content delivery, private origin access, cloud security and website deployment.

## Cost Considerations

The project uses AWS services that may incur charges depending on account eligibility, usage and applicable free allowances. AWS Billing and Budgets are used to monitor spending.

## Future Improvements

- Automate deployment using GitHub Actions.
- Add a custom domain using Amazon Route 53.
- Configure monitoring and logging.
- Improve website security and performance.

---

**Project Type:** Beginner Cloud Engineering Project  
**Cloud Provider:** Amazon Web Services (AWS)
## Architecture Diagram

![AWS Architecture](screenshots/aws-architecture.png)
