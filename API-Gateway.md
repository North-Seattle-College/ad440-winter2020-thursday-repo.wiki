# link to API Gateway
Root URL: (https://api.2edusite.com)

Feature branch https://api.2edusite.com/feature-sprint{Sprint_Number}

[ dev branch](https://api.2edusite.com/dev)

[ prod branch](https://api.2edusite.com/prod)

API Gateway is used for creating, publishing, maintaining, monitoring, and securing REST APIs at any scale. API developers can create APIs that access AWS backend resources (DB, Lambda, etc.)

API Gateway creates REST APIs that are HTTP-based, Adhere to the [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) protocol with stateless client-server communication.
AWS API Gateway supports standard HTTP methods such as GET, POST, PUT and DELETE.

# Architecture
API Gateways acts as a "front door" for application to access data, business logic and so on. It is capable of accepting and processing up to hundreds of thousands of concurrent API calls, including traffic management, authorization and access control, monitoring, and API version Management.
![AWS API Gateway Architecture Diagram](https://docs.aws.amazon.com/apigateway/latest/developerguide/images/Product-Page-Diagram_Amazon-API-Gateway-How-Works.png)

# Create New API Gateway
## Manual Method
1. From **Service** menu, choose API Gateway
2. Choose **Create API**
3. Under **Choose the protocol**, choose **REST**
4. Under **Choose new API**, choose **New API**
5. Under Setting:
    * For **API name**, enter `api_gateway_name`
    * **Description** field is optional
    * Leave **Endpoint Type** set to **Regional**
6. Choose **Create API**

## Script Method
[Swagger under this link](https://app.swaggerhub.com/apis/UnTamedLaw/keymanagement/4.0#/default/updatePropertyKeybundle) is used by go to **Resources** under the **Action** dropdown select import.


# HTTP Method Based Calls of Lambda Functions
## Manual Method
1. From the API Gateway Console **Actions** dropdown menu, choose **Create Method**
2. Under the resource name (**/**), you'll see a dropdown menu. Choose **GET** (or whatever HTTP method you want to use for the Lambda function) and then choose the checkmark icon to save your choice
3. In the **/ -GET -Setup** pane, for **Integration type**, choose **Lambda Function**
4. Choose **Use Lambda proxy integration**
5. For **Lambda Region**, choose the Region where you created your Lambda function
6. In the **Lambda Function** field, type any Character and then choose **the_GET_Lambda_Function** (or whatever Lambda function that is appropriate) from the dropdown menu. Leave Use **Default Timeout** checked. Choose **Save** to save your choice.
7. When the **Add Permission to Lambda Function** popup appears, choose **OK** to grant API Gateway premission.
You will see a **/-GET-Method Execution** pane:
![](https://docs.aws.amazon.com/apigateway/latest/developerguide/images/apigateway-get-method-execution-boxes.png)

## Script Method
Run intergration_type_set_stgVar.py in ./Automation/api_gateway/ 

# Deploy REST API
Once your API is created, you can deploy using the following method:

## Manual Method
1. From the **Actions** dropdown menu, choose **Deploy API**
2. From the **Deployment stage** dropdown, choose **[New Stage}**
3. For **Stage name**, enter `prod`
4. Choose **Deploy**
5. In the `prod` **Stage Editor**, note the **Invoke URL** at the top. It should be in the format of: `https://someKindHashHere.execute-api.yourRegion.amazonaws.com/prod`
You can either choose the **Invoke URL** on the **Stage Editor** to test the API, or you can use a tool like cURL or POSTMAN to test the API

## Script Method
This step has to be done manually as boto3 api-gateway v1 api does not allow the setting of autoDeployment.

# Path

## Manual Method
1. Go to API Gateway Console
2. Under **Action**, choose **Create Resource**
3. Enter **Resource Name**
4. In **Resource Path**, you can add path parameter using bracket. For example, if you want a path of `https://..../user' enter {user} here
5. Check **Enable API Gateway CORS**
6. select **Create Resource

## Script Method
This can be set by deploy new swagger to the gateway.

# Stage Variables
The API Gateway Stage Variables allows the API Gateway routing to different Lambda functions base on client side access of gateway stage. This confronts to our development paradigm. 

Stage Variables are variables that can be assigned to each stage.

## Manual Method
Resource Method **Integration Request** Lambda Function can be set to read stage variables and then trigger the corresponding Lambda base on variable value. 
1. Put `${stageVariables.YouStageVariableName}` in Lambda Function
2. Click check mark on the right
3. Copy the code text in pop-up and replace the `${stageVariables.YouStageVariableName}` part on the `--function-name` line with the Lambda function you want to be triggered by the method, and execute the codes in AWS CLI. (For multiple functions, you need to do this part multiple times for each function to grant permission to trigger the functions.)
4. click **OK**
5. Deploy to all necessary stages.

To add a stage variable go to **Stages** on left side bar:
1. Choose the stage you want to assign the variable to
2. Select **Stage Variables** tag on right side window
3. Click **Add Stage Variable**
4. Put the same exact name in **Name** text field
5. Put the same exact name of the Lambda function you want to trigger in **Value**
6. Click check mark on the right

## Script Method
Run stage_build_apiGateway.py in ./Automation/api_gateway/ for building stage

Run lambda_stage_cariable_enable_apiGateway.py in ./Automation/api_gateway/ to allow invocation of lambdas for the stage.

# Method Request
Method request allows you to set up how your API is parsing the http communications that are coming from the client and pass it to the backend (Lambdas).

## Manual Method
* Go to **Method Request** under the method you want to edit.
### for URL Query String or Headers
* Add new query string or header under the corresponding drop down and click on the "+" sign
* Enter the name then click the check mark on the right
* If it is a required part of the request, click on the **Requeired** check box
### for Request Body
* Go to **Models** on the left panel
* Click on **Create** button
* Input **Model name**, **Content type**, **Model description**
* Under the **Model schema** put in your [JSON Schema](https://json-schema.org/), if you are editing an exist model, click on the pencil icon.
* On **Resources/Method Execution/Method Request** under the **Requst Body** dropdown click to add the model

## Script Method
deploy via swagger

# Mapping Template
## Integration Request
Used the following template: [How to create a Request object for your Lambda event from API Gateway](https://kennbrodhagen.net/2015/12/06/how-to-create-a-request-object-for-your-lambda-event-from-api-gateway/)
for generic passing of request from API gateway to Lambda functions.

A single line `{"statusCode":sc}` is used for OPTION method, sc being an integer status code which is setup in OPTION's response method and integration.

## Integration Response
See the alternative method section of the status code handling section below for details.

# Logging
Logging for API gateway is provided by 3 separate services: CloudWatch (execution logging and access logging), CloudTrail logs API Gateway API management operations, and AWS X-Ray which allows developer trace latency issues with APIs. CloudTrail require no setup.

## Manual Method
### API Execution Logging with CloudWatch
By default API Gateway metric data is automatically sent to CloudWatch in one-minute interval.
* Under API Gateway console, select **Stage** on the left panel
* Select the stage you want to setup CloudWatch logging. Then select **Logs/Tracing**
* Select Checkbox on **Enable CloudWatchLogs**, select level (normally **ERROR**) and make decision on 2 optional options
* Click **Save Changes**

### API Access Logging with CloudWatch
* With CloudWatch execution logs enabled, go to **CloudWatch** console and select **Log groups** under **Logs** on left hand panel
* Click gear icon on the right, and select **ARN** checkbox
* In **Filter** search box, type `API-Gateway-Execution-Logs` and find the log group of the stage you want to add. It should be in the `PI-Gateway-Execution-Logs_{rest-api-id}/{stage_name}` formate. Copy the ARN displaced on the right
* Go to **API Gateway** console, and go to **Stage\Logs/Tracing**
* Check **Enable Access Logging**
* Paste then ARN into **Access Log Destination ARN** text box, delete the `:*` at the very end
* In **Log Format** choose the example format by click on the format button underneath (we use JSON)
* Click **Save Changes**

# Export API Gateway

* On **API Gateway** console, **Stages/Export** select **Export as Swagger**

# Configurate SSL Certificated Custom Domain for APIs (Regional)
This allows you to use your custom domain to invoke your APIs.

## Perquisites:
* A SSL Certified domain name (api.2edusite.com) **IMPORTANT** for regional API gateway, certificate must be in the same region as your API.
* If Cert. is issued by 3rd party, import cert into ACM (Amazon Certificate Manager)

## Manual Method
* On API Gateway console, choose **Custom Domain Names** on the left pane
* Choose **Create New Custom Domain name**
* API protocol: **HTTP**
* **Domain Name** : api.2edusite.com
* **Security Policy**: TLS 1.2
* **Endpoint Configuration**: **Regional**
* Choose cert from **ACM Certificate** drop-down list
* Add **Base Path Mappings**
    * In **Destination** select the APIs you want to associated with the domain
    * **Path** and **Stage** is left empty, so from root path goes to the stage of the same name
* Click Save
* Copy the **Target Domain Name**, this is the TDN automatically created in CloudFront by AWS, if it is Edge Enhanced.
* Go to Route53 for the **Hosted Zone** for the domain
* **Create Record Set** 
    * **Type** A
    * **Alias** Yes
    * **Alias Target** paste the **Target Domain Name** here
    * **Routing Policy** Simple
* Save

## Script Method

### create custom domain (in api gateway)
`aws apigateway create-domain-name --domain-name 'api.2edusite.com' --endpoint-configuration types=REGIONAL --regional-certificate-arn '{Cert_Arn_In_ACM}'`

### add base path
`aws apigateway create-base-path-mapping --domain-name 'api.2edusite.com' --base-path '' --rest-api-id {Your_API_Gateway_ID} --stage ''`

### add record in R53
`aws route53 change-resource-record-sets --hosted-zone-id ｛Your_Hosted_Zone_ID｝--change-batch {file://path/to/your/setup-dns-record.json}`

(see Route53 Export section for how to export your current zone file)

# Response Code Handling
Response code handling in API Gateway is base on the regex of the header of the response, list of currently agreed code/keyword list as follow (keyword is case sensitive):

* 200: Default
* 201: Created
* 204: No Content
* 400: Bad Request
* 403: Forbidden
* 404: Not Found
* 405: Not Allowed
* 500: Server Error

The current work flow for handling the error codes is that the API team put the response code for their method in the swagger, Devops team runs `cors_enable_apiGateway.py` which scan over all resources' methods' response codes and implemented keyword regex (alone with CORS header parameters). 

If new error code currently is not a part of the list above needs to be added, or if the pattern for regex needs to be changed, the API team needs to notify the Devops team responsible personal.

## Script Method
Run cors_enable_apiGateway.py in ./Automation/api_gateway/ 

## Alternative Implementation as of 03/25/2020
Due to problem in backend implementation of response keyword to actual header in Lambda functions, an alternative method for status code handling is implemented by having 200 code for each method (even those that do not have a 200 status), and implementing a mapping template on the response side for the 200 code only. This mapping template will read through the response the api is sending back, and find keywords which triggers overwrite in the gateway response status code. This implementation should not effect the frontend development as the api can be accessed normally. And while it has some potential short comings (as the mapping are no way inclusive of all cases, the error response fall through the mapping may have 200 status attached), it will make the backend status code handling possible. It is recommended to revert back to the original standard method (code is only commented out in the script) once the backend developers find the way to implementing their response header correctly. 
