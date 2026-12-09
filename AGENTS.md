# AGENTS.md: Scalekit Spring Boot example (scalekit-springboot-example)

Java Spring Boot app that signs users in with Scalekit SSO: `POST /auth/login` returns an authorize URL, and a React UI on port 3000 shows the signed-in user. Entry point: `src/main/java/com/scalekit/scalekitspringbootexample/ScalekitSpringBootExampleApplication.java`.

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:8080/auth/callback` |
| Login request | `POST http://localhost:8080/auth/login {}` |
| Scopes | `openid profile email` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

No extra organization or SSO connection. The login body may include `connectionId`, `organizationId` and `email` (all optional). The code sets no scopes: Java SDK 2.6.2 then sends `openid profile email`. `auth.redirect.url`, `auth.host.url` and `auth.ui.url` stay in `application.properties`.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |

Spring Boot does not read `.env` itself. The run command loads it, and `application.properties` references `${SCALEKIT_ENVIRONMENT_URL}`, `${SCALEKIT_CLIENT_ID}` and `${SCALEKIT_CLIENT_SECRET}`.

## Setup and run (from this folder)
```bash
./mvnw -q -DskipTests package
set -a && . ./.env && set +a && ./mvnw spring-boot:run
```

## Expected output
`Tomcat started on port 8080`. `POST /auth/login` with `{}` returns `{"url":"https://<your-env>/oauth/authorize?…"}`. The UI is a second terminal, not part of this run command: `cd web && npm install && npm start`, then open http://localhost:3000. After the simulator login, the API redirects the browser to that UI.

## Scalekit calls
`new ScalekitClient(environmentUrl, clientId, clientSecret)`, `authentication().getAuthorizationUrl`, `authentication().authenticateWithCode`.

## How to adapt
- Add a scope: `options.setScopes(...)` before `getAuthorizationUrl`. Unset, the SDK sends `openid profile email`.
- Force an organization or connection: send `organizationId` or `connectionId` on `POST /auth/login`. `email` becomes `login_hint`.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- This app's Redirect URI is `auth.redirect.url` in `application.properties` (`http://localhost:8080/auth/callback`), not an env var. `.env` holds only the three `SCALEKIT_` values.
- The check-run command starts the API only. The page at http://localhost:3000 needs `cd web && npm install && npm start`.
- `auth.ui.url` is where the callback sends the browser (`http://localhost:3000`). The API listens on 8080.
