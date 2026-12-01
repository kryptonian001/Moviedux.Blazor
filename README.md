# Moviedux

## Authentication

The web app uses Auth0 Universal Login. Configure `Auth0:Domain` and
`Auth0:ClientId`, and provide `Auth0:ClientSecret` through .NET user secrets
or another secure configuration provider. Do not commit credentials.

For the HTTPS development profile, add
`https://moviedux-web.dev.localhost:7156/callback` to the Auth0 application's
Allowed Callback URLs and `https://moviedux-web.dev.localhost:7156/` to its
Allowed Logout URLs. Add equivalent URLs for any other app origins you use.
The login and logout pages initiate Auth0's hosted flows and return to the
home page afterward.