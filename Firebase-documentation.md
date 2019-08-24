# How to log users in with Facebook
Tutorial: https://firebase.google.com/docs/auth/android/facebook-login
* `On the Facebook for Developers site, get the App ID and an App Secret for your app.` Go [here](https://developers.facebook.com/apps/2584135774978145/settings/basic/) to get them.

* `Then, make sure your OAuth redirect URI (e.g. my-app-12345.firebaseapp.com/__/auth/handler) is listed as one of your OAuth redirect URIs in your Facebook app's settings page on the Facebook for Developers site in the Product Settings > Facebook Login config.` In your app settings on https://developers.facebook.com/sa/apps/<my-app-id>, make sure that you add the Facebook Login product. Then under "Client OAuth Settings" enter the URL in the "Valid OAuth redirect URIs" box.

* Then, on the Facebook for developers console, add the Login Product to your app. To generate the hash (used for authentication etc), follow this scheme using the keytool: `keytool -exportcert -alias YOUR_RELEASE_KEY_ALIAS -keystore YOUR_RELEASE_KEY_PATH | openssl sha1 -binary | openssl base64`. In my case, this was: `keytool -exportcert -alias androiddebugkey -keystore "C:\Users\Aljoša\.android\debug.keystore" | "C:\Users\Aljoša\openssl\bin\openssl" sha1 -binary | "C:\Users\Aljoša\openssl\bin\openssl" base64`. Note: **This way of creating a hash has proven to be incorrect, despite it is advised to use it in the facebook developers section!** To get the right hash for your project, execute this code in one of the activities:
```java
try {
                PackageInfo info = getPackageManager().getPackageInfo("neuron.android.com.neuron", PackageManager.GET_SIGNATURES);
                for (Signature signature : info.signatures) {
                    MessageDigest md = MessageDigest.getInstance("SHA");
                    md.update(signature.toByteArray());
                    Log.d("KeyHash:", Base64.encodeToString(md.digest(), Base64.DEFAULT));
                }
            } catch (PackageManager.NameNotFoundException e) {
                Log.e("KeyHash:", e.toString());
            } catch (NoSuchAlgorithmException e) {
                Log.e("KeyHash:", e.toString());
            }
```