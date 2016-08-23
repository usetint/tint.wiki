In order to get Tint to work with Bitbucket, you will need to create an OAuth consumer. To do so, go to your account page and click on "OAuth" under the header "Access Management". From there, click the "Add consumer" button.

We use OAuth 2, so you will need to set the Callback URL.

Make sure you set the following permissions as required:

- Account
    - Email
    - Read
- Repositories
    - Read
    - Write
    - Admin
- Webhooks
    - Read and write

Once you've done this, copy the Consumer's key to the environment variable BITBUCKET_KEY and the secret to the environment variable BITBUCKET_SECRET.

You should be all set! Restart the server and you should have a login with Bitbucket option.