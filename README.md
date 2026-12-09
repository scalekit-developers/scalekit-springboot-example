# Scalekit Spring Boot example: browser → Scalekit SSO

A Java Spring Boot API that signs a user in with Scalekit SSO, with a React UI on a second port. Scalekit handles login, so the code never stores a token.

**Apps:** this app · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/scalekit-springboot-example.
If the current folder isn't this example in a clone of that repo, run
`git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-springboot-example.git` and `cd scalekit-springboot-example`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** `POST /auth/login` returns a URL on your environment's `/oauth/authorize`. In a second terminal, start the UI (`cd web && npm install && npm start`) and open http://localhost:3000. Sign in with any `@example.com` address and complete Scalekit's SSO simulator. The API then sends the browser back to that UI, signed in.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites

- Java 17 or newer (the Maven wrapper downloads Maven) and a [Scalekit](https://scalekit.com) account
- Node.js 20+, for the React UI in `web/`
- Git, so the clone can bring in the `web` submodule

## Run it yourself

Clone the repo:

```bash
git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-springboot-example.git
cd scalekit-springboot-example
```

1. In the Scalekit dashboard, open **Developers → Settings → API Credentials** and copy the environment URL, client ID and client secret. Under **Authentication → Redirect URLs**, add `http://localhost:8080/auth/callback`.
2. `cp .env.example .env` and paste the three Scalekit values. Each variable has a one-line comment. `application.properties` reads them as `${SCALEKIT_…}`. Leave `auth.redirect.url`, `auth.host.url` and `auth.ui.url` as they are.
3. Install and run the API:

   ```bash
   ./mvnw -q -DskipTests package
   set -a && . ./.env && set +a && ./mvnw spring-boot:run
   ```

4. In a second terminal, start the UI and open http://localhost:3000:

   ```bash
   cd web && npm install && npm start
   ```

## How it works

| Step | What happens | Scalekit call |
|---|---|---|
| 1 | `POST /auth/login` builds an authorize URL from the JSON body | `getAuthorizationUrl` |
| 2 | The browser signs in. Scalekit redirects to `GET /auth/callback` | `authenticateWithCode` |
| 3 | The API sets a `uid` cookie and redirects to `auth.ui.url` (`http://localhost:3000`) | |

Scopes are the SDK default: `openid profile email`. The UI calls `GET /auth/me` with that cookie.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Could not resolve placeholder `SCALEKIT_CLIENT_ID` | The run command must load `.env` (`set -a && . ./.env && set +a && ./mvnw spring-boot:run`) |
| `redirect_uri` mismatch | Dashboard entry and `auth.redirect.url` must both be `http://localhost:8080/auth/callback` |
| API is up but http://localhost:3000 does not load | Start the UI: `cd web && npm install && npm start` |

## Files

`src/main/java/controllers/AuthController.java` (login, callback) · `src/main/resources/application.properties` · `.env.example` · `web/` (React UI submodule)

SDK: `scalekit-sdk-java` 2.6.2
