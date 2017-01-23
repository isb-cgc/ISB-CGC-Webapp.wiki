# This is a work in progress to hopefully replace the previous deployment documentation. This should outline the new structure of the code and how it connects to the CloudSQL instance. Some steps may be out of date.

The new refactored code relies only on the ISB-CGC-Common repository and no longer depends on the ISB-CGC-API repository. It has been largely adapted to [this](https://cloud.google.com/python/django/flexible-environment) example. There are still a couple of instances where the Google Appengine library is being referenced, but over time those can be removed and leave just a Django application.

This was all refactored when it was discovered that the old deployment Docker we were using was deprecated and no longer included the google_appengine library. This meant that we needed to import the library ourselves for areas that they are being used. However, that caused the file limit to be hit. The resulting solution is to not serve static files. If we do not serve static files from within the flex environment, then there are no file limits. 

New deployments will get their static files from a Public Read-Only Google Cloud Bucket. Static files are uploaded through the deployment process. **It gets uploaded in the [gcloud-pull-staging-files.sh](https://github.com/isb-cgc/ISB-CGC-Webapp/blob/master/shell/gcloud-pull-staging-files.sh). This should be moved to happen only on deployments in the circle.yml file.**

# New Cloud Deployments

1. Authorized the proper APIs
2. Create proper credentials
  - Web Client ID
    - All URLs below may also require the https:// versions
    - Javascript Origins should include
      - http://localhost:8080
      - https://\<your-app-id\>.appspot.com/
    - Redirect URIs
      - http://localhost:8080
      - http://localhost:8080/google/login/callback/
      - http://\<your-app-id\>.appspot.com/
      - http://\<your-app-id\>.appspot.com/google/login/callback/
    - Once created, you should download the JSON file and place it in the root of your code directory and should be pulled down for deployments.
  - Service Account
    - Select P12 key. Once created, it should automatically download a .p12 file. You will need to convert this into a .pem key and place it in the root of your code directory.
    - Also create a new JSON private key file and place it in the root of your code directory.
    - These should be available to be pulled down for deployments. The private_key.json is less important because those are usually generated in the deploying instances using the [gcloud_authentocate.sh](https://github.com/isb-cgc/ISB-CGC-Webapp/blob/master/shell/gcloud_authenticate.sh).
3. CloudSQL Database
  - Create a second generation instance. The AppEngine Flex environment can only connect to a second generation database according to the Google Documentation. Provide the instance with enough RAM and disk space. 
  - Create a database with proper users and permissions.
  - Import metadata and feature definition tables from a previous dump or other database.
  - Run Django migrations
  - Create a Django superuser if it has not been created yet.
  - Run add_site_ids.py with proper connections to CloudSQL instance.
  - Run add_alldata_cohort.py with proper connections to CloudSQL instance
  - Connect to the CloudSQL database and do the following:
    - INSERT INTO socialaccount_socialapp (provider, name, client_id, secret) VALUES ('google', 'Google', \<Web-Client-ID\>, \<Web Client Secret\>)
    - INSERT INTO socialaccount_socialapp_sites (socialapp_id, site_id) VALUES \<Whatever combination of the newly created Social App Id and the Site Ids that were inserted\>
4. Follow documentation on how to setup the CircleCI environments. 

  
