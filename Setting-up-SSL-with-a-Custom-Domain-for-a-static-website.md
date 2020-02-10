## Overview
This wiki details configuring a custom domain for a static website with SSL.  

## Setting up your s3 bucket
The first step in this task is to set up an s3 bucket configured for static website hosting.  
- You will want to be sure that you have an s3 bucket setup for static website hosting.  
- The name of the bucket should be the name of your custom domain.  For instance, if your custom domain is www.2edusite.com, then the name of your bucket ought to be www.2edusite.com.  
- turn off 'block all public access' for you static s3 site.  
- Use the following bucket policy: 
`{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::www.2edusite.com/*"
        }
    ]
}`
- Upload your website content into the s3 bucket.

Resources: [Hosting a Static Website with s3](https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)

## Request your SSL Certificate
If you are using AWS Certificate Manager to issue your SSL certificates for a website, then **you need to setup your certificate in us-east-2**.
For the purposes of this project, this is precisely what we are doing.  Again, **you must request your certificate in us-east-2**, otherwise you will not be able to access your custom domain name website with SSL!

- In your AWS console, switch your location to us-east-2.  
- Enter into AWS Certificate Manager.  
- Request a certificate
- Type in the name of the domain that you would like registered.  In our case, www.2edusite.com
- You will then choose DNS Validation
- Add appropriate tags, and then confirm and request the certificate.
It can take several hours for the certificate to be issued and propogated.  

Resources: [Request a public certificate with AWS](https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request-public.html)

## Set up Cloud Front
Next you will need to setup a cloud front distribution.  
- In your AWS console, navigate to CloudFront.
- Create Distribution.
- You want to get started creating a distribution for the web.  
- Enter the endpoint url for your s3 bucket for the CloudFront distributions origin domain name.  
- For Viewer Protocol Policy, choose Redirect HTTP to HTTPS
- For Alternate Domain Names (CNAMEs) type in your custom domain (www.2edusite.com).
- Under SSL Certificate, you will select Custom SSL Certificate.  Under the input, select the certificate you created for the website that we generated in the Request SSL Certificate part.  Note, if you did not set up your certificate in us-east-2, you will not see your certificate auto populate in the field box.  You will not be able to apply your certificate if it was not generated in us-east-2.  
- Finish and Create Distribution


Resources: [Using CloudFront to serve HTTPS requests](https://aws.amazon.com/premiumsupport/knowledge-center/cloudfront-https-requests-s3/)

## Configuring Route53