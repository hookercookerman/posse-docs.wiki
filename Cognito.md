Hosted UI is pretty much required, but it's not that bad as you can skip the UI form entirely when doing 3rd party federation; it's basically there for the redirect to Facebook and OAuth handling.

When setting up the pool, you'll need to create a public domain for where that's hosted and setup the Social IDP for Facebook on the user pool. The user will go to your page, probably click the "Login with Facebook" button, and your code, using amplify.js would then run Auth.federatedSignIn({provider: 'Facebook'}). This then redirects to the Hosted UI, which immediately redirects to Facebook, the user signs in, redirects back to Hosted UI, redirects back to your page (also a configuration in the User Pool). 

You would then have a Hub.listener registered on your page, which waits for OAuth tokens from Cognito and to notify you the user successfully logged in. Most of this process is documented here, https://aws-amplify.github.io/docs/js/authentication

Once the user authenticates, your user pool settings can control the liveliness of the JWT tokens they receive and how long until they expire.

See #1