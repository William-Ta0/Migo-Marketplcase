# Deployment environment variables

Keep real credentials in Render or Vercel's environment variable settings, not in Git or frontend bundles. Use the current deployment configuration as the source of truth and rotate any credential that was previously committed. Do not reuse the old values.

## Backend

Configure the following server-side variables as required by your deployment:

- `MONGODB_URI`
- `NODE_ENV`
- `JWT_SECRET`
- `FIREBASE_PROJECT_ID`
- `FIREBASE_PRIVATE_KEY_ID`
- `FIREBASE_PRIVATE_KEY_BASE64`
- `FIREBASE_CLIENT_EMAIL`
- `FIREBASE_CLIENT_ID`
- `FIREBASE_AUTH_URI`
- `FIREBASE_TOKEN_URI`
- `FIREBASE_AUTH_PROVIDER_CERT_URL`
- `FIREBASE_CLIENT_CERT_URL`
- `FRONTEND_URL`

## Frontend

- `REACT_APP_API_URL`: public backend API URL only. Never include passwords, tokens or private keys in frontend environment variables.

Redeploy after updating the provider's settings. Verify the application's database connection and authentication using authorized test accounts without logging secret values.
