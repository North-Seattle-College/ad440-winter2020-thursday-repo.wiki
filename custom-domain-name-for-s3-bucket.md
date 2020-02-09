I used route 53 to make a custom domain name. 
Domain name was already bought and registered.
Went to hosted zones and created a record set.
gave it an alias and linked the bucket.

To add an Alias record for your root domain (example.com)
Open the Route 53 console at https://console.aws.amazon.com/route53/.
Note
If you don't already use Route 53, see Step 1: Register a Domain in the Amazon Route 53 Developer Guide. After completing your setup, you can resume the instructions.
Choose Hosted Zones.
In the list of hosted zones, choose the name of the hosted zone that matches your domain name.
Choose Create Record Set.
Specify the following values:
Name
Accept the default value, which is the name of your hosted zone and your domain.
For the root domain, you do not need to enter any additional information in the Name field.
Type
Choose A – IPv4 address.
Alias
Choose Yes.
Alias Target
In the S3 website endpointssection of the list, choose the same bucket name that appears in the Name field, for example example.com (s3-website-us-west-2).
Alias Target lists a bucket if:
You configured the bucket as a static website.
The bucket name is the same as the name of the record that you're creating.
The current AWS account created the bucket.
If another AWS account created the bucket, in the Alias Target, you can enter the Amazon S3 website endpoint for the Region where the bucket was created. For a complete list of Amazon S3 website endpoints, see Amazon S3 Website Endpoints.
Routing Policy
Accept the default value of Simple.
Evaluate Target Health
Accept the default value of No.
The screenshot below shows the alias record for the root domain, example.com:
Choose Create.
To add an alias record for your subdomain (www.example.com)
In the hosted zone for your root domain (example.com), choose Create Record Set.
Specify the following values:
Name
For the subdomain, enter www in the box.
Type
Choose A – IPv4 address.
Alias
Choose Yes.
Alias Target
In the S3 website endpoints section of the list, choose the same bucket name that appears in the Name field, for example, www.example.com (s3-website-us-west-2).
Routing Policy
Accept the default value of Simple.
Evaluate Target Health
Accept the default value of No.
The screenshot below shows the alias record for www.example.com, the subdomain:
Choose Create.
Changes generally propagate to all Route 53 servers within 60 seconds. When propagation is done, you'll be able to route traffic to your Amazon S3 bucket by using the names of the alias records that you created in this procedure.