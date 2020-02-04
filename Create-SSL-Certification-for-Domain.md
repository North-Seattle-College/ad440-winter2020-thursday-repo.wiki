SSL Certification allows secure (https://) access to your domain.

# Public Certificate From Amazon Certificate Manager (ACM) Using DNS Verification

**Important** ACM public certificate CANNOT be exported

* Click **Request a certificate** from ACM console
* Select **Request a public certificate**
* **Add domain names** enter your domain name, there can be multiple for one cert. It also support wide  card (*)
* Choose **DNS validation**
* Click **Review**, then once info is correct, click **Confirm and request**
* You will be asked to add a CNAME record with **Name** and **Value** to your DNS
* **Name** is in the format of `_randomString.domain.name.`, in DNS this maybe referred as Host, and should be entered in truncated form (aka. only the `_randomString`) part.
* **Value** is in the format of `_randomString.someString.aws.validation.`, in DNS this maybe referred as "Point to", and the whole thing should be entered.
* Once record is created, click **Continue** on ACM
* You should see green **Issued** mark for the cert, and in dropdown all domains should be with **Validation status** of Success
