## Overview
This wiki details configuring a custom domain for a static website with SSL.  

## Setting up your s3 bucket
The first step in this task is to set up an s3 bucket configured for static website hosting.  You will want to be sure that you have an s3 bucket setup for static website hosting.  The name of the bucket should be the name of your custom domain.  For instance, if your custom domain is www.2edusite.com, then the name of your bucket ought to be www.2edusite.com.  

turn off 'block all public access' for you static s3 site.  

Use the following bucket policy: 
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

Upload your website content into the s3 bucket.

Resources: [Hosting a Static Website with s3](https://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)

## Request your SSL Certificate


## Set up Cloud Front


## Configuring Route53