Travis CI can automatically upload your build to Amazon S3 after a successful build.
For a configuration, add the following to your .travis.yml with a desired configuration:

***

`env:`
 `CI=false npm run build`
`language: node_js`
`node_js:`
`- node`
`jobs:`
  `include:`
  `- name: {task name}`
    `before_install:`
    `- {before install script}`
    `script:`
    `- npm test`
    `- npm run build`
    `deploy:`
      `skip_cleanup: true`
      `provider: s3`
      `access_key_id: {Access Key Id }`
      `secret_access_key: {Access Key}`
      `bucket: {Bucket to deploy into}`
      `acl: {Access Policy for the bucket}`
      `region: {AWS Region}`
      `local_dir: {directory to deploy}`
      `on:`
        `repo: {Repository to set a trigger{`
        `branch: {Branch to set a trigger}`
    `branches:`
      `only:`
      `- {branch to a trigger}`


Set skip_cleanup to true to prevent Travis CI from deleting your build artifacts.
Set it to have Travis CI to only upload a single folder to S3. You need to use the local_dir option to do so. This example uploads the build directory of your project to S3