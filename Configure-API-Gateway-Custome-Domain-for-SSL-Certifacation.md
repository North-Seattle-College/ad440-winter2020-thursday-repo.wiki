# Overview
This is to allow encrypted connection between the client and your API. Since it is facing the developers not normal users, I see no needs for redirect for http to https. If developer cannot even get the path right, they have no business invoking the API.

# Getting the SSL Certification
Amazon Certificate Manager (ACM) manages all certs for internal resources/services of AWS. If you use a cert issued by 3rd part authority (like Let's Encrypt), you still have to import the cert to ACM. Since ACM can issue certs too, it is chosen for the project.
For more details, please see [Create SSL Certification for Domain](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Create-SSL-Certification-for-Domain)

# Migrate DNS over from GoDaddy to Route53
During cooperation with Toddy, we decided it is easier to migrate the DNS for the domain `2edusite.com` to Route53, so all DNS related management, including the validation process can be managed by the Dev'Ops team.

To accomplish this, I first created a hosted zone in Route53. And Toddy changed the DNS name server(NS) record to the set of 4 name server addressed of the R53 hosted zone. This accomplished the migration to Route53, as there is no need for migrate additional records. See more details at [Migrate A Infrequently Accessed Domain to R53](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Route-53) of the wiki.

# Validate Application of Certificate
In ACM, I use the web console and choose to create a new **Public** cert. After fill in all info. This generates a CNAME record that need to be added to the DNS. Since we already have the R53 hosted zone setup. This is as easy as click the "Add Record to Route 53" button under each of the domain/sub-domain name under the cert.

# Apply Certificate to API Gateway
If the custom domain has already been setup, all you need to do is go into the API Gateway console and under **Custom Domain Name** click edit the custom domain block, then choose ACM Certificate you want to attached to the custom domain.

But in the case of the project, I setup the new custom domain for api.2edusite.com and fill in the relevant info, which generated a **Target Domain Name** for the API.

I then copy this target domain name and use it to created an A type record in R53 with the domain name as the name and target domain name as the alias. 

See more details at [Configurate SSL Certificated Custom Domain for APIs (Regional)](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/API-Gateway) of the wiki.

# Testing
* try to access methods of the api gateway from https://api.2edusite.com/... use cUrl or POSTMAN.

**Expected output:**
you should get responds from lambda function.
* Change the link to http:// or any other random spelling of api.2edusite.com

**Expected output:**
you should not pass the gateway, and will get something like server unresolved
* Using curl -vvI https://api.2edusite.com

**Expected output:**
you should see schannel: SSL/TLS connection with api.2edusite.com port 443
