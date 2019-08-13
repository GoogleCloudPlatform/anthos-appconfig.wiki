Use Case - Firebase JWT Auth

* Namespace: uc-firebase


## Setup
```bash
gsutil cat  gs://anthos-appconfig_public/deploy/${RELEASE_NAME}/examples/use-cases/uc-firebase/deploy-apps.yaml | kubectl apply -f -

```
Use igcognito window
```bash
echo "http://${INGRESS_ISTIO_HOST}/app/tasks.html" -> http://35.197.81.170/app/tasks.html

```

+ Navigate to http://${INGRESS_ISTIO_HOST}/app/tasks.html in browser
  - Missing JWT - Fails (see Login Link)
  
[[/images/global/ignognito-no-jwt-auth-fails-link-for-login.png|No JWT - Login Page - with Link]]

+ Click Login (create user)
  
[[/images/global/igconito-no-jwt-requires-login.png|No JWT - Login Page - Link]]

+ JWT provided - get to data

[[/images/global/authenticated-firebase-screen.png|Token is passed and validated in app]]

+ Inspection to the the Firebase JWT

[[/images/global/jwt-token-firebase.png|Token is passed and validated in app]]

Login
See Tasks (This is broken for now, please keep)
