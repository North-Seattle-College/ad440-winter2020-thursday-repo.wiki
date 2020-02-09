# Description
Route 53 is a Dynamic DNS service provided by AWS. It allows you to create the "hosted zone" for your domain, and easily routing traffics to your aws services (with dynamic IP).

# Migrate A Infrequently Accessed Domain to R53
* Create a Public Hosted Zone in R53 console for your domain
* Copy the 4 [Name Server](https://en.wikipedia.org/wiki/Name_server) addresses for the zone that is associated with the domain
* In your domain registrar or current DNS create a NS record with the name server addresses. This will transfer the control to R53

# Routing Traffic To Domain To Target AWS Service

You can either use CNAME or A record to achieve this:

## A (Use this for root routing)
* **Name** left blank
* **Alias** **Yes**
* **Alias Target** select target URL you want to route to
* **Routing Policy** Simple [To see the full list of Routing Policies here](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
* Click **Save**

## CNAME
* **Name** input the top level domain you want to route from
* **Alias** **No**
* **Value** input the target URL here
* **Routing Policy** Simple [To see the full list of Routing Policies here](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
* Click **Save**

# Export Hosted Zone Records
To export hosted zone records for backup, use the following command:

`aws route53 list-resource-record-sets --hosted-zone-id {yourHostedZoneID} --output json`

This will give your a copy of your hosted zone records in specified output format.

**Warning: DO NOT UPLOAD THIS RECORD TO GITHUB!!!!**

It is a good hobbit to export a copy before you do any modification to the hosted zone records. (PLEASE, we already have cases of someone went in and break some working record!)
