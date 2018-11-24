# How do I configure Google OAuth?

You will need an OAuth Client ID from the [Google Developer Console](https://console.developers.google.com)

See [Google's Guide on Using OAuth](https://developers.google.com/identity/protocols/OAuth2)

Once you have a Client ID:

Edit `.env` or your environment variables and set `USE_GOOGLE_OAUTH=true` and `GOOGLE_OAUTH_CLIENT_ID=yourclientid`

Edit `client/src/config/keys.json` and set `GoogleLoginEnabled = true` and `GoogleClientID = 'yourclientid'`

# How do I disable Google OAuth?

Edit `.env` or your environment variables and set `USE_GOOGLE_OAUTH=false`

Edit `client/src/config/keys.json` and set `GoogleLoginEnabled = false`
