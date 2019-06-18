The following steps are performed for every Gen3-style "data commons" "foo" that we add:

We set up a secondary Cloud Identity domain of foo.renci.org with user group-admin@foo.renci.org that has permissions to create and manipulate groups in foo.renci.org (and essentially no other permissions), and put the group-admin email address in Cirrus's GOOGLE_CLOUD_IDENTITY_ADMIN_EMAIL. We will set GOOGLE_IDENTITY_DOMAIN to "foo.renci.org".

GSuite Admin will need to set up real user login(s) under foo.renci.org s.t. the real user(s) can create and admin GCP projects.

The subdomain admin user will set up a GCP project "fence" (or maybe make it generic to all services in the commons, including indexd, wts, etc.?) under Cloud Identity foo.renci.org. Fence will go on a VM in this project. The service account will be in the project and values for Fence/Cirrus config properties GOOGLE_API_KEY, GOOGLE_PROJECT_ID, GOOGLE_APPLICATION_CREDENTIALS all will reflect the project.

In foo.renci.org Cloud Identity domain the service account will have these OAuth2 API scopes authorized:

https://www.googleapis.com/auth/admin.directory.group,
https://www.googleapis.com/auth/admin.directory.group.readonly,
https://www.googleapis.com/auth/admin.directory.group.member,
https://www.googleapis.com/auth/admin.directory.group.member.readonly,
https://www.googleapis.com/auth/admin.directory.user.security

Try with the GCS data buckets in the above project first and then move them to another project as soon as everything works, at which point will set the GOOGLE_STORAGE_CREDS to point to credentials created in the data project.