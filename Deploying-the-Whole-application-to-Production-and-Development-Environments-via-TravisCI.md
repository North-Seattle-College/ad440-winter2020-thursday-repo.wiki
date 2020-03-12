# Deploying the Whole application to Production and Development Environments via TravisCI

## For the UI Team & Lambda Team
Everything is automated in TravisCI, so long as you **don't push any breaking changes** to the development or master branches, then TravisCI will successfully deploy the latest UI changes to the appropriate environment.  However, if there is a **breaking change**, then the build will fail and the application will not deploy.  A **breaking change** is a change that would cause the app to fail to load when you run npm start in the command at the root level of the React application.  

## Deploying the React application to the appropriate AWS S3 bucket
- There two different deploy jobs in our TravisCI script: deploy_prod_s3 & deploy_dev_s3 which deploy our front end React application to an appropriate s3 bucket set to host a static website.  
- After the job is named (either _deploy_prod_s3_ or _deploy_dev_s3_), a script is run which determines the api endpoint based on the Repo branch that TravisCI is building.  Details on how the script works to set the API Endpoint can be found [here](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Configuring-the-API-Endpoint-at-Deployment).
- TravisCI then navigates into the UI directory
- TravisCI runs npm run build inside the UI directory in order to create a build folder for deployment to the appropriate s3 bucket.  
- The next step in the TravisCI script deploys the React application to the appropriate s3 bucket in AWS.  The code for that looks like this:
```
deploy:
      skip_cleanup: true
      provider: s3
      access_key_id: "$AWS_ACCESS_KEY2_ID"
      secret_access_key: "$AWS_SECRET_ACCESS_KEY2"
      bucket: www.2edusite.com
      acl: bucket_owner_full_control
      region: us-west-2
      local_dir: build
      on:
        repo: North-Seattle-College/ad440-winter2020-thursday-repo
        branch: $TRAVIS_BRANCH
```

The documentation regarding S3 deployment via TravisCI can be found [here](https://docs.travis-ci.com/user/deployment/s3/)

## Lambda Deployment
The deployment of the applications Lambda Functions to AWS can be found [here](https://github.com/North-Seattle-College/ad440-winter2020-thursday-repo/wiki/Deploying-Lambdas-to-Dev-and-Prod-via-TravisCI)