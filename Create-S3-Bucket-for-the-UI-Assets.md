## Introduction
UI needs specific image files to be accessible from an S3 bucket. This page defines how the files will be made available now and in future builds.
## Prerequisites
1. Sign-up for and have access to necessary resources, e.g. S3.
1. S3 buckets for development (www-dev.2edusite.com) and production (www.2edusite.com).
## S3 Bucket Characteristics
1. Content is not deleted with each build
1. Files with same name are overwritten, timestamp displayed
## Design
1. Upload image files to S3 buckets www-dev.2edusite.com and www.2edusite.com. (Uploading the files makes them immediately available to the UI team.)
1. Place files in the /UI/public folder of a feature branch
1. Push files to GitHub and merge the changes with the development branch. (Pushing the files to GitHub and merging with development will guaranty that the files are redeployed to the S3 buckets with each build. This protects against the files being accidentally deleted from the S3 buckets.)  


