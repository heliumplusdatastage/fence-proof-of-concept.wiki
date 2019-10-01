## Ouath2 flow to user to log in and allow client to get user's id_token
(0) Fence admin must first create a new Fence client for each application accessing Fence as a client

```
fence-create client-create --client fence-test-client4 --urls https://dev-auth.commonsshare.org/testfenceclient --username fence-test-client-username4

('yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46', '<secret key>')
```
Then it is necessary to create an HTTP Basic Authorization header using the secret. This can be done with custom create_oidc_client_token_auth_header.py utility or some other encoding tool:
```
python2.7 ~/create_oidc_client_token_auth_header.py yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46 GG739gy9h0ixEaFO04rASYE7mVbfVSv2ek55iMljXiZKOaLMOGOR7sZ
Authorization: Basic eU9VUGpOWGJlMEt6V0Y4TFpFWlM0Rk9zMXlQaE5CbHdsblJkSXg0NjpHRzczOWd5OWgwaXhFYUZPMDRyQVNZRTdtVmJmVlN2MmVrNTVpTWxqWGlaS09hTE1PR09SN3Na
```
(1) Client: Hit Oauth2 /authorize endpoint (from Web browser or a client that respects redirects):

The user trying to log in must be in the RENCI "organization" in Google [the "internal organization" per https://support.google.com/cloud/answer/6158849?hl=en] and must be set up in in Fence's user.yaml file.
```
https://dev-auth.commonsshare.org/fence/oauth2/authorize?client_id=yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46&response_type=code&redirect_uri=https%3A%2F%2Fdev-auth.commonsshare.org%2Ftestfenceclient&scope=openid&confirm=yes

Response "callback" URL: https://dev-auth.commonsshare.org/testfenceclient/?code=2tcwaIOeg7bpWpKR0EjdRzxJxzayCkTYE8VicpfZfhYAlTQq2d
```
(2) Client: Replace "code" parameter in the following request with the "code" parameter from above response (NB: each "code" is short-lived and can only be used once), and then hit the /oauth2/token endpoint (the Authorization header must be pre-created for each Fence client that is registered. Normally this is done only once):
```
$ curl -X POST "https://dev-auth.commonsshare.org/fence/oauth2/token" -H "Authorization: Basic eU9VUGpOWGJlMEt6V0Y4TFpFWlM0Rk9zMXlQaE5CbHdsblJkSXg0NjpHRzczOWd5OWgwaXhFYUZPMDRyQVNZRTdtVmJmVlN2MmVrNTVpTWxqWGlaS09hTE1PR09SN3Na" -H "accept: */*" -H "Content-Type: application/x-www-form-urlencoded" -d "grant_type=authorization_code&redirect_uri=https%3A%2F%2Fdev-auth.commonsshare.org%2Ftestfenceclient&client_id=yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46&scope=openid&code=2tcwaIOeg7bpWpKR0EjdRzxJxzayCkTYE8VicpfZfhYAlTQq2d"
```
Response is a long JSON string containing "id_token" field 
```
{"access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImZlbmNlX2tleV8yMDE5LTAyLTIyVDIxOjA0OjMzKzAwOjAwIn0.eyJjb250ZXh0Ijp7InVzZXIiOnsicG9saWNpZXMiOltdLCJnb29nbGUiOnsicHJveHlfZ3JvdXAiOm51bGx9LCJpc19hZG1pbiI6ZmFsc2UsIm5hbWUiOiJzaG9mZm5lckByZW5jaS5vcmciLCJwcm9qZWN0cyI6e319fSwianRpIjoiODRmNGE1MDctYThjZS00NDdlLWJjMGEtYjFlNDg0NmUwYmYyIiwiYXVkIjpbIm9wZW5pZCIsInlPVVBqTlhiZTBLeldGOExaRVpTNEZPczF5UGhOQmx3bG5SZEl4NDYiXSwiZXhwIjoxNTU0OTEyNzA2LCJhenAiOiJ5T1VQak5YYmUwS3pXRjhMWkVaUzRGT3MxeVBoTkJsd2xuUmRJeDQ2IiwiaXNzIjoiaHR0cHM6Ly9kZXYtYXV0aC5jb21tb25zc2hhcmUub3JnL2ZlbmNlIiwiaWF0IjoxNTU0OTExNTA2LCJwdXIiOiJhY2Nlc3MiLCJzdWIiOiIyIn0.f3QvfrMOIoTEahDYiFzfdMHPztcwX4ARnOBxLtYDgsbT6svaOAjYFt-AQ7RsUh-Zud3ZYrucSSFUkhPbqjktQu9ebcbAqUgtulimB4CmeJYEW8sZAqB3px2C-a6Dn0njeN6pE36wEGvPt00K5NTm_gYyw1AZr-YWQdlJCtHQwYLf9i6ABa5QY6LjQdvqOORflYUEmM3gXZ5GR-wE88ITv4Kl7xjPw4J2m_ahSeJZxTIXbk3TS4SQA3IVzy5SKEXfXDOBblsL1ExJL_HzcR1zVRSYHIKpGASk58WK_yG1SVu9aaZgNKmSkC71uW9K8KNxSYbksYdvW8Q7fMMUcMmrUg", "expires_in": 1200, "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImZlbmNlX2tleV8yMDE5LTAyLTIyVDIxOjA0OjMzKzAwOjAwIn0.eyJhdWQiOlsib3BlbmlkIiwieU9VUGpOWGJlMEt6V0Y4TFpFWlM0Rk9zMXlQaE5CbHdsblJkSXg0NiJdLCJpc3MiOiJodHRwczovL2Rldi1hdXRoLmNvbW1vbnNzaGFyZS5vcmcvZmVuY2UiLCJpYXQiOjE1NTQ5MTE1MDYsImp0aSI6IjczOTU3MTM0LTZjMDEtNGY2MC04NWUxLWNhNDkyNjAyZGVjNCIsImNvbnRleHQiOnsidXNlciI6eyJwaG9uZV9udW1iZXIiOm51bGwsImRpc3BsYXlfbmFtZSI6bnVsbCwibmFtZSI6InNob2ZmbmVyQHJlbmNpLm9yZyIsImlzX2FkbWluIjpmYWxzZSwicG9saWNpZXMiOltdLCJlbWFpbCI6bnVsbCwicHJvamVjdHMiOnt9fX0sImF1dGhfdGltZSI6MTU1NDkxMTUwNiwiYXpwIjoieU9VUGpOWGJlMEt6V0Y4TFpFWlM0Rk9zMXlQaE5CbHdsblJkSXg0NiIsImV4cCI6MTU1NDkxMjcwNiwicHVyIjoiaWQiLCJzdWIiOiIyIn0.c6yz7xjh3eSyD0N5yaeImAwgsV8zgq2gAXgN4e4Vp38m8QUX1t0mr80QvKmTHGW-9wHeyPW9lC3oOTVFfkOjnyLHlql-laWJYjeS-_vMOmC9a24vNk7ygUwgEhdC_MhrRMkZPo3ewY4PFTLRGLoi3feQT4l6Ur4xrhTaTIB3YF1KlAVdNXU-gYFzTevKjzk4N8uo_65HPqZp7np2YqaPPLwG5pgnspaedY40Ij2FzzWsQMKRkwsjEqFbu3h2SppAWJuEjQohsY96jj9pInMYD3z2oEHdG23pZDbsLt3XbTOvI5F2nOklgCHRmQvz_lxYQ9vQpIq7Ih1Dwl2LuwEt1A", "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImZlbmNlX2tleV8yMDE5LTAyLTIyVDIxOjA0OjMzKzAwOjAwIn0.eyJhenAiOiJ5T1VQak5YYmUwS3pXRjhMWkVaUzRGT3MxeVBoTkJsd2xuUmRJeDQ2IiwianRpIjoiM2IxZGNlYjgtZjliYi00ODJkLTk5ZTQtMDg0ZjMxZDk1OTc0IiwiYXVkIjpbIm9wZW5pZCIsInlPVVBqTlhiZTBLeldGOExaRVpTNEZPczF5UGhOQmx3bG5SZEl4NDYiXSwiZXhwIjoxNTU3NTAzNTA2LCJpc3MiOiJodHRwczovL2Rldi1hdXRoLmNvbW1vbnNzaGFyZS5vcmcvZmVuY2UiLCJpYXQiOjE1NTQ5MTE1MDYsInB1ciI6InJlZnJlc2giLCJzdWIiOiIyIn0.AWntgEwYKCry4lbEnGY8zeQ-fLT1kLW5IwvfB_CE3wnO6gXmO_g2N90tixyAT-ztrihzfdx7CThd7FHGH_bb169f__PBSXz8AlkN2li36ZHgi6svIqJuCK605XjJ6Ilx0ZG2X8x3KLMMHrwo3LTf7dNXljmYHGmVdsLaLhqtAughAEpt5gRaqbN6UPdlHUUn63WvIp5jBNzkdS05LMYEze7wNHzRoMaJyYnMp3vty_fiFWwxxvkesukfRBIKO0eVdl01oE1X9LLq7GU_HrgRr0CyQQ1g0iP422IXp98wXWujZvbHkeKNxujMvwKSY6oqb_V5MEMAT1RfCrfedl80_Q", "token_type": "Bearer"}

$ fence_microservice_client@dev-he-auth2:~/stage-fence-client-utils$ python2.7 decode_jwt_id_token.py ./dev-jwt_public_key.pem "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImZlbmNlX2tleV8yMDE5LTAyLTIyVDIxOjA0OjMzKzAwOjAwIn0.eyJhdWQiOlsib3BlbmlkIiwieU9VUGpOWGJlMEt6V0Y4TFpFWlM0Rk9zMXlQaE5CbHdsblJkSXg0NiJdLCJpc3MiOiJodHRwczovL2Rldi1hdXRoLmNvbW1vbnNzaGFyZS5vcmcvZmVuY2UiLCJpYXQiOjE1NTQ5MTE1MDYsImp0aSI6IjczOTU3MTM0LTZjMDEtNGY2MC04NWUxLWNhNDkyNjAyZGVjNCIsImNvbnRleHQiOnsidXNlciI6eyJwaG9uZV9udW1iZXIiOm51bGwsImRpc3BsYXlfbmFtZSI6bnVsbCwibmFtZSI6InNob2ZmbmVyQHJlbmNpLm9yZyIsImlzX2FkbWluIjpmYWxzZSwicG9saWNpZXMiOltdLCJlbWFpbCI6bnVsbCwicHJvamVjdHMiOnt9fX0sImF1dGhfdGltZSI6MTU1NDkxMTUwNiwiYXpwIjoieU9VUGpOWGJlMEt6V0Y4TFpFWlM0Rk9zMXlQaE5CbHdsblJkSXg0NiIsImV4cCI6MTU1NDkxMjcwNiwicHVyIjoiaWQiLCJzdWIiOiIyIn0.c6yz7xjh3eSyD0N5yaeImAwgsV8zgq2gAXgN4e4Vp38m8QUX1t0mr80QvKmTHGW-9wHeyPW9lC3oOTVFfkOjnyLHlql-laWJYjeS-_vMOmC9a24vNk7ygUwgEhdC_MhrRMkZPo3ewY4PFTLRGLoi3feQT4l6Ur4xrhTaTIB3YF1KlAVdNXU-gYFzTevKjzk4N8uo_65HPqZp7np2YqaPPLwG5pgnspaedY40Ij2FzzWsQMKRkwsjEqFbu3h2SppAWJuEjQohsY96jj9pInMYD3z2oEHdG23pZDbsLt3XbTOvI5F2nOklgCHRmQvz_lxYQ9vQpIq7Ih1Dwl2LuwEt1A"

Decoded token:
{u'context': {u'user': {u'phone_number': None, u'display_name': None, u'name': u'shoffner@renci.org', u'is_admin': False, u'policies': [], u'email': None, u'projects': {}}}, u'aud': [u'openid', u'yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46'], u'iss': u'https://dev-auth.commonsshare.org/fence', u'jti': u'73957134-6c01-4f60-85e1-ca492602dec4', u'exp': 1554912706, u'auth_time': 1554911506, u'azp': u'yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46', u'iat': 1554911506, u'pur': u'id', u'sub': u'2'}

Token validation:
Traceback (most recent call last):
  File "decode_jwt_id_token.py", line 34, in <module>
    main()
  File "decode_jwt_id_token.py", line 22, in main
    claims.validate()
  File "/home/fence_microservice_client/.local/lib/python2.7/site-packages/authlib/jose/rfc7519/claims.py", line 64, in validate
    self.validate_exp(now, leeway)
  File "/home/fence_microservice_client/.local/lib/python2.7/site-packages/authlib/jose/rfc7519/claims.py", line 160, in validate_exp
    raise ExpiredTokenError()
authlib.jose.errors.ExpiredTokenError: expired_token: The token is expired
```
## Get or generate user API key

The access_token used to create an API key must be created in a user session (as below) because Fence will not create an access token with the required "credentials" audience on behalf of a client or user - only in a session. (See fence-2.7.1/fence/jwt/token.py. See also fence-2.7.1/fence/resources/user/user_session.py for details on user session.)

The user trying to log in must be in the RENCI "organization" in Google [the "internal organization" per https://support.google.com/cloud/answer/6158849?hl=en] and must be set up in in Fence's user.yaml file.

(1) Hit authorization endpoint and get access_token cookie for session

Open FF tab to Web Developer -> Network
```
https://dev-auth.commonsshare.org/fence/oauth2/authorize?client_id=yOUPjNXbe0KzWF8LZEZS4FOs1yPhNBlwlnRdIx46&response_type=code&redirect_uri=https%3A%2F%2Fdev-auth.commonsshare.org%2Ftestfenceclient&scope=openid&confirm=yes
```
Under Method, click GET that corresponds to the 200 Status and in the right sidebar go to Cookies. Copy access_token cookie string.

(2a) To get current user's list of API keys, plug access_token in here:
```
curl "https://dev-auth.commonsshare.org/fence/credentials/api" -H "Authorization: Bearer <access_token>"
```
Result will be a JSON list of API keys such as 
```
{
  "jtis": []
}
```
(2b) To create an API key for current user, plug the session access_token from above in the request below. Also include the scope value(s) that will be needed in the access_tokens that will be created using the API key.

For example, to access the /data endpoint, "scope=data" must be sent as a request parameter or else when the API key is subsequently used an error "Invalid token : [401] - Authentication Error: missing audiences: set(['data'])"} will be thrown. Also, "scope=user" must be set if a signed URL is being requested or the request will crash due to a Fence bug. More at fence/blueprints/storage_creds/api.py.

To send multiple scopes, send as multiple POST parameters with the name "scope":
```
curl -X POST "https://dev-auth.commonsshare.org/fence/credentials/api" -H "accept: */*" -H "Content-Type: application/x-www-form-urlencoded" -H "Authorization: Bearer <access_token>" -d "scope=data" -d "scope=user"

{
  "api_key": "<long encoded JWT access token>", 
  "key_id": "6e6856fe-6d13-48ef-9af6-c378f052890a"
}
```
### Obtaining an API key can also be done in a browser (FF):
```
Open a tab and open Web Developer -> Web Console -> Network tab

Substitute target Fence endpoint's URL in place of "m1.europa .." below:

http://m1.europa.renci.org/oauth2/authorize?client_id=hGwB2MuuKQrargO3bgoWOQiJtMPiA1WTsslJPduU&response_type=code&redirect_uri=http%3A%2F%2Fm1.europa.renci.org%2F&scope=openid&confirm=yes

In the network tab on the 200 response line do "edit and resend"

Change method to POST
Change URL to http://m1.europa.renci.org/credentials/api
Add request headers:
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer <access_token from Storage tab>
Cookie: csrftoken=<csrftoken from previous response>

Request Body: scope=data&scope=user

Click Send, then click on 200 response and go to Response -> Response payload to get returned JSON containing API key
```

