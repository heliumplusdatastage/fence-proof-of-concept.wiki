NB: this is a work in progress, based mostly on discussions with Gen3 as well as their documentation. However, we have not set up our dev version for fence-proof-of-concept exactly like this; the project (with service accounts, etc.) is under renci.org but the domain-wide delegation is from renci-a.org, which is also where the groups live.

The following steps are performed for every Gen3-style "data commons" secondary domain renci-foo.org that we add:

RCIADMIN sets up a secondary Cloud Identity domain of renci-foo.org and a renci-foo.org "domain admin" user that can create and admin GCP projects in the renci-foo.org domain and act as administrator of the Cloud Identity domain.

RCIADMIN sets up group-admin@renci-foo.org user that has permissions to create and manipulate groups in the domain (and no other permissions).

The domain admin sets up a GCP project to contain auth resources such as VMs and other resources for Fence, indexd, WTS, etc. and sets resource quotas for this project.

The domain admin creates a service account in the project for Fence and gives it the relevant permissions:

```
In GCP Console -> IAM & Admin -> Service Accounts -> CREATE SERVICE ACCOUNT -> Name: <project name>-fence

In GCP Console -> IAM & admin create "Gen3 Fence (Cirrus) Storage Management Role with ID "projects/<project name>/roles/fence.storagemanager" and add following permissions (see https://github.com/uc-cdis/cirrus --> Credentials):

- Service Account Admin -to manage service accounts
- Service Account Token Creator -to manage service account keys
- Service Account Key Admin -to delete service account keys
- Viewer -to see project information
- Storage Admin -to manage Google Storage buckets
? Security Reviewer -to view IAM policies

Results:

23 assigned permissions
iam.serviceAccountKeys.create
iam.serviceAccountKeys.delete
iam.serviceAccountKeys.get
iam.serviceAccountKeys.list
iam.serviceAccounts.create
iam.serviceAccounts.delete
iam.serviceAccounts.get
iam.serviceAccounts.getAccessToken
iam.serviceAccounts.getIamPolicy
iam.serviceAccounts.implicitDelegation
iam.serviceAccounts.list
iam.serviceAccounts.setIamPolicy
iam.serviceAccounts.signBlob
iam.serviceAccounts.signJwt
iam.serviceAccounts.update
resourcemanager.projects.get
storage.buckets.create
storage.buckets.delete
storage.buckets.get
storage.buckets.getIamPolicy
storage.buckets.list
storage.buckets.setIamPolicy
storage.buckets.update

This sort of error means that more permissions are needed (see https://github.com/uc-cdis/cirrus --> Credentials):
{
  "error": {
    "code": 403,
    "message": "The caller does not have permission",
    "status": "PERMISSION_DENIED"
  }
}
In GCP Console -> In IAM->ADD [Permissions for project "<project name>"] add "<project name>@... as" New Member with Role set to "Gen3 Fence (Cirrus) [..]"

In GCP Console -> IAM & admin -> Service accounts -> <service account name> check [] Enable G Suite Domain-wide Delegation // this may have to be after domain admin enables G Suite Domain.. step below
Client ID: <long integer> -> Click "?" - VIEW CLIENT to see details 
```
The domain admin enables G Suite Domain-wide Delegation per https://developers.google.com/identity/protocols/OAuth2ServiceAccount#delegatingauthority (the steps under "Then, an administrator of the G Suite domain must complete the following steps"). For step 6 the domain admin authorizes these OAuth2 API scopes for the service account:
```
https://www.googleapis.com/auth/admin.directory.group,
https://www.googleapis.com/auth/admin.directory.group.readonly,
https://www.googleapis.com/auth/admin.directory.group.member,
https://www.googleapis.com/auth/admin.directory.group.member.readonly,
https://www.googleapis.com/auth/admin.directory.user.security
```
The domain admin creates a "ervice account key" (JSON credentials) per https://cloud.google.com/iam/docs/creating-managing-service-account-keys, puts the JSON credentials file in the container bind mount config dir (with path specified in GOOGLE_APPLICATION_CREDENTIALS, below). See also https://cloud.google.com/blog/products/gcp/help-keep-your-google-cloud-service-account-keys-safe.

The domain admin creates a Google "API key" at https://console.developers.google.com, restricts the service account to certain URLs, and from logged-in browser session enables APIs by going to (1) https://console.developers.google.com/apis/api/admin.googleapis.com/overview and (2) https://console.developers.google.com/apis/api/iam.googleapis.com/overview?project=dev-helx-auth-data

[TODO put relevant Fence setup steps here]
- "The domain admin creates an OAuth 2.0 client ID"
- etc.

The Fence admin sets CIRRUS_CFG properties for the following to the values for the project from above:
```
GOOGLE_API_KEY: '<Google API key>'
GOOGLE_PROJECT_ID: '<project ID to be managed by Cirrus (TODO: CAN THIS BE LEFT OUT?)>'
GOOGLE_APPLICATION_CREDENTIALS: '<absolute path to JSON credentials file for service accoun key>'
GOOGLE_STORAGE_CREDS: ''
GOOGLE_ADMIN_EMAIL: '<admin email for service account'
GOOGLE_IDENTITY_DOMAIN 'renci-foo.org'
GOOGLE_CLOUD_IDENTITY_ADMIN_EMAIL: 'group-admin@renci-foo.org'
```
When launched, the Fence container creates a bucket which automatically create GBAGs, wire service account's permissions up to the bucket, etc. The indexd-stub metadata files (in docker build) must point to this bucket.

POSSIBLE TODO: Move the GCS data buckets to another project, at which point will set the GOOGLE_STORAGE_CREDS to point to credentials created in the data project.

Cirrus setup: https://github.com/uc-cdis/cirrus
Cloud Identity console: https://cloud.google.com/identity/