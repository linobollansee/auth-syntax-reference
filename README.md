# Auth Syntax Reference (Sorted by Frequency)

| Syntax / Keyword | Description | Freq | Example |
|------------------|-------------|------|----------|
| `npm install auth0` | Installs the Auth0 SDK/library | VC | `npm install auth0` |
| `import { Auth0Client } from '@auth0/auth0-spa-js'` | Imports Auth0 client class (SPA) | VC | `const auth0 = new Auth0Client({ domain, clientId, redirect_uri });` |
| `const auth0 = new Auth0Client({...})` | Initializes the Auth0 client instance | VC | `const auth0 = new Auth0Client({ domain: '…', clientId: '…' });` |
| `auth0.loginWithRedirect()` | Redirects the user to login via Auth0 (SPA) | VC | `await auth0.loginWithRedirect();` |
| `auth0.handleRedirectCallback()` | Handles the callback after login redirect and processes tokens | VC | `const result = await auth0.handleRedirectCallback();` |
| `auth0.getUser()` | Fetches the authenticated user profile info | VC | `const user = await auth0.getUser();` |
| `auth0.logout({ returnTo: '...' })` | Logs the user out and optionally redirects | VC | `auth0.logout({ returnTo: window.location.origin });` |
| `new AuthenticationClient({domain, clientId, clientSecret})` | Server-side Auth0 SDK for authentication API | VC | `const authClient = new AuthenticationClient({ domain: '…', clientId: '…' });` |
| `new ManagementClient({domain, token})` | Server-side Auth0 SDK for management API (users, roles, etc.) | VC | `const mgmt = new ManagementClient({ domain: '…', token: '…' });` |
| `auth0.authorize({ audience, scope, redirectUri })` | SPA SDK method that triggers OAuth2 / OIDC authorize flow | C | `auth0.authorize({ audience: 'https://api.example.com', scope: 'openid profile email', redirectUri: 'https://app.example.com/callback' });` |
| `auth0.parseHash({ hash: window.location.hash })` | Parses the URL hash after implicit (or hybrid) Auth response | C | `auth0.parseHash({ hash: window.location.hash }, function(err, authResult) { ... })` |
| `const { Auth } = '@auth/core'` | Import Auth.js core for server-side auth handling | C | `import { Auth } from '@auth/core';` |
| `Auth(request, { providers: [...] })` | Creates Auth.js handler with multiple providers | C | `const resp = await Auth(req, { providers: [Auth0Provider({ clientId, clientSecret })] });` |
| `import Auth0Provider from '@auth/core/providers/auth0'` | Imports Auth0 provider for Auth.js | C | `import Auth0Provider from '@auth/core/providers/auth0';` |
| `await getSession()` | Retrieves current user session (Next.js / Auth.js) | C | `const session = await getSession();` |
| `getAccessTokenSilently()` | Retrieves an access token without redirect (SPA) | C | `const token = await auth0.getTokenSilently();` |
| `getAccessTokenWithPopup()` | Opens a popup to renew a token interactively | C | `const token = await auth0.getTokenWithPopup();` |
| `useAuth0()` | React hook for accessing Auth0 context (React SDK) | C | `const { user, loginWithRedirect, logout } = useAuth0();` |
| `withPageAuthRequired(handler)` | Protects Next.js API route/page | C | `export default withPageAuthRequired(handler);` |
| `getSession(req, res)` | Extracts Auth0 session server-side (Next.js SDK) | C | `const session = await getSession(req, res);` |
| `handleLogin(req, res)` | Next.js Auth0 route for initiating login | C | `await handleLogin(req, res);` |
| `handleCallback(req, res)` | Handles Auth0 callback in Next.js API route | C | `await handleCallback(req, res);` |
| `handleLogout(req, res)` | Logs out user server-side in Next.js API route | C | `await handleLogout(req, res);` |
| `auth0.passwordlessStart({ email, connection, send })` | Starts a passwordless authentication flow (email link or OTP) | LC | `auth0.passwordlessStart({ email: 'user@example.com', connection: 'email', send: 'link' });` |
| `auth0.passwordlessLogin({ email, connection, verificationCode })` | Completes a passwordless login flow using the code/link | LC | `auth0.passwordlessLogin({ email: 'user@example.com', connection: 'sms', verificationCode: '123456' });` |
| `user_profile.email_verified` | Property in the Auth0 user profile indicating email verification status | LC | `if (!user.email_verified) { /* ask to verify */ }` |
| `app_metadata`, `user_metadata` | Objects in Auth0 user profile for custom data | LC | `user.app_metadata = { roles: ['admin'] };` |
| `rules` | Auth0 scripts executed during authentication to modify tokens or user context | LC | `function(user, context, callback) { user.app_metadata = {...}; callback(null, user, context); }` |
| `actions` | Auth0 post-login extensibility mechanism (Node.js environment) | LC | `exports.onExecutePostLogin = async (event, api) => { api.idToken.setCustomClaim('roles', event.user.app_metadata.roles); }` |
| `createAccessToken()` | Generates a signed JWT (custom auth systems) | LC | `const token = createAccessToken({ sub: user.id });` |
| `verifyAccessToken(token)` | Validates JWT using public key or secret | LC | `const payload = verifyAccessToken(token);` |
| `passport.authenticate('auth0', {...})` | Auth0 strategy for Passport.js middleware | R | `app.get('/login', passport.authenticate('auth0', { scope: 'openid email profile' }));` |
| `jsonwebtoken.sign(payload, secret)` | Signs a JSON Web Token | R | `const token = jwt.sign({ sub: user.id }, process.env.JWT_SECRET);` |
| `jsonwebtoken.verify(token, secret)` | Verifies JWT validity | R | `const data = jwt.verify(token, process.env.JWT_SECRET);` |
| `getManagementToken()` | Gets a Management API token via client credentials | R | `const token = await mgmt.getAccessToken();` |
