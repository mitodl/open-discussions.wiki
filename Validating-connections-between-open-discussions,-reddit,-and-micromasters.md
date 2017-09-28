Verify that these micromasters variables have meaningful values:

 - `OPEN_DISCUSSIONS_API_USERNAME` - should be a username
 - `OPEN_DISCUSSIONS_BASE_URL` - The absolute base URL for the open-discussions instance, formatted like `https://discussions-ci.odl.mit.edu/`
 - `OPEN_DISCUSSIONS_COOKIE_DOMAIN` - should be odl.mit.edu
 - `OPEN_DISCUSSIONS_JWT_SECRET` - should look like a secret
 - `OPEN_DISCUSSIONS_REDIRECT_URL` - should be the same as OPEN_DISCUSSIONS_BASE_URL
 - `MICROMASTERS_CORS_ORIGIN_WHITELIST` - should be a list of one item, the open-discussions host (same as from `OPEN_DISCUSSIONS_BASE_URL`) `['discussions-ci.odl.mit.edu']`

Verify that these open-discussions variables have meaningful values:

 - `OPEN_DISCUSSIONS_REDDIT_CLIENT_ID` - should look like a client id
 - `OPEN_DISCUSSIONS_REDDIT_SECRET` - should look like a secret
 - `OPEN_DISCUSSIONS_REDDIT_URL` - should be the base URL for reddit, formatted like `https://discussions-reddit-ci.odl.mit.edu`
 - `OPEN_DISCUSSIONS_REDDIT_ACCESS_TOKEN` - should look like an access token
 - `OPEN_DISCUSSIONS_JWT_SECRET` - should look like a secret
 - `OPEN_DISCUSSIONS_CORS_ORIGIN_WHITELIST` - should be a list of one item, the micromasters host. For example: `micromasters-ci.odl.mit.edu`

Verify that access to reddit is protected using `OPEN_DISCUSSIONS_REDDIT_ACCESS_TOKEN` in the header. You should not be able to see reddit without this token in your header.

On the reddit instance go to `/prefs/apps`. Verify that `OPEN_DISCUSSIONS_REDDIT_CLIENT_ID` matches the value right under the title of one of the 'developed applications'. Click 'edit' and match the 'secret' to `OPEN_DISCUSSIONS_REDDIT_SECRET`.

Go to this URL, substituting your base URL and admin username

    https://your.reddit.base.url.here/api/v1/generate_refresh_token?username=your_admin_username_here

You should see a JSON object being returned with an access and refresh token.

Also verify that:
 - both base URLs end with `odl.mit.edu`, to match the value set for the cookie domain above.
 - `OPEN_DISCUSSIONS_JWT_SECRET` matches between open-discussions and micromasters.
 - A user exists on open-discussions with the same username as the value for `OPEN_DISCUSSIONS_API_USERNAME`
 - The right feature flags are turned on in micromasters: `FEATURE_OPEN_DISCUSSIONS_CREATE_CHANNEL_UI`, `FEATURE_OPEN_DISCUSSIONS_POST_UI`, `FEATURE_OPEN_DISCUSSIONS_USER_SYNC`.
 - 