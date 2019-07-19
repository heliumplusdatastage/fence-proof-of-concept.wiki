The following steps are performed for every Gen3-style "data commons" secondary domain renci-foo.org that we add:

RCIADMIN sets up a secondary Cloud Identity domain of renci-foo.org with user group-admin@renci-foo.org that has permissions to create and manipulate groups in renci-foo.org (and essentially no other permissions). 

Cloud Identity admin sets up a real user as renci-foo.org admin that can create and admin GCP projects in the renci-foo.org domain.

The renci-foo.org admin sets up a GCP project to contain auth resources such as VMs, projects, and other resources for Fence, indexd, WTS, etc. 

The renci-foo.org admin sets up an API key for the project.

The renci-foo.org admin creates a service account in the project and gives it the following permissions:
```
[TODO]
```
The renci-foo.org admin gives "domain-wide delegation of authority" to the service account and authorizes these OAuth2 API scopes:
```
https://www.googleapis.com/auth/admin.directory.group,
https://www.googleapis.com/auth/admin.directory.group.readonly,
https://www.googleapis.com/auth/admin.directory.group.member,
https://www.googleapis.com/auth/admin.directory.group.member.readonly,
https://www.googleapis.com/auth/admin.directory.user.security
```
The Fence admin sets CIRRUS_CFG properties for the following to the project's values:
```
GOOGLE_API_KEY: '<api key for the project>'
GOOGLE_PROJECT_ID: '<project ID to be managed by Cirrus (TODO: CAN THIS BE LEFT OUT?)>'
GOOGLE_APPLICATION_CREDENTIALS: '<absolute path to json credentials file for service account>'
GOOGLE_STORAGE_CREDS: ''
GOOGLE_ADMIN_EMAIL: '<Admin email for Google Cloud Project (should be a service account)'
GOOGLE_IDENTITY_DOMAIN 'renci-foo.org'
GOOGLE_CLOUD_IDENTITY_ADMIN_EMAIL: 'group-admin@renci-foo.org'
```
TODO: The GCS data buckets in the above project first and then move them to another project as soon as everything works, at which point will set the GOOGLE_STORAGE_CREDS to point to credentials created in the data project.

Cirrus setup: https://github.com/uc-cdis/cirrus