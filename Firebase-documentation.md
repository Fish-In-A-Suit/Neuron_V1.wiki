# How to log users in with Facebook
Tutorial: https://firebase.google.com/docs/auth/android/facebook-login
* `On the Facebook for Developers site, get the App ID and an App Secret for your app.` Go [here](https://developers.facebook.com/apps/2584135774978145/settings/basic/) to get them.

* `Then, make sure your OAuth redirect URI (e.g. my-app-12345.firebaseapp.com/__/auth/handler) is listed as one of your OAuth redirect URIs in your Facebook app's settings page on the Facebook for Developers site in the Product Settings > Facebook Login config.` In your app settings on https://developers.facebook.com/sa/apps/<my-app-id>, make sure that you add the Facebook Login product. Then under "Client OAuth Settings" enter the URL in the "Valid OAuth redirect URIs" box.