Use Case #6 - Firebase JWT Auth
Namespace: uc-firebase


gsutil cat  gs://anthos-appconfig_public/deploy/${RELEASE_NAME}/examples/use-cases/uc-firebase/deploy-apps.yaml | kubectl apply -f -
Use igcognito window
Navigate to http://${INGRESS_ISTIO_HOST}/app/tasks.html in browser
Missing JWT - Fails (see Login Link)
Login
See Tasks (This is broken for now, please keep)
