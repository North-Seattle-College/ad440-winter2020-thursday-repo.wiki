# link to API Gateway
[ https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/Feature](Feature branch)

[ https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/dev](dev branch)

[ https://ez9pmaodek.execute-api.us-west-2.amazonaws.com/prod](prod branch)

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
This section will be filled in the future.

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
This section will be filled in the future.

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
This section will be filled in the future.

# Path

## Manual Method
1. Go to API Gateway Console
2. Under **Action**, choose **Create Resource**
3. Enter **Resource Name**
4. In **Resource Path**, you can add path parameter using bracket. For example, if you want a path of `https://..../user' enter {user} here
5. Check **Enable API Gateway CORS**
6. select **Create Resource

## Script Method
This section will be filled in the future.

# Stage
The API Gateway Stage Variable allows the API version control with Lambda function aliases. It also allows calling different Lambda functions based on the stage/branch is on. (This is what we use in the project)

## Manual Method
### Lambda Version Control (not used)
* **Create Lambda Function Aliases**
    1. Choose the Lambda Function
    2. From **actions**, select **Create alias**
    3. create alias: **test** and points to version **$LATEST**
    4. create alias: **prod** and points to version **1**
* **Create Stages in API Gateway**
    1. Go to API Gateway Console
    2. From left side, under **YourAPIName** select **Stages**
    3. Create `test` and `prod` stage
    4. On the **Stage Variables** tab, **Add Stage Variable** with **Name** `alias` and **Value** `prod` or `test` for corresponding stage.
    5. Click the check mark on the right
* **API Integration**
    1. From left side, Under **YourAPIName** select **Resources**
    2. Select the HTTP method under the desire path
    3. Choose **Integration Request** block
    4. Select **Lambda Function** as **Integration type**
    5. For **Lambda Region** choose the Lambda function region
    6. Click edit on **Lambda Function** and enter `testGET:${stageVariable.alias}` as the Lambda Function
        * `testGET` is the name of the Lambda Function, `alias` is an user-defined stage variable, it should match the one you created before.
    7. Copy the code in the pop-up window after click the check mark.
    8. On your CLI with AWS CLI enabled, paste and execute the given command but change the last part of `--function-name` `${stageVariables.alias}` to `test` for test stage and `prod` for prod stage. Execute once for each stage.

### Branch Control
will update

## Script Method
This section will be filled in the future.



