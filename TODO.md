# TODO

## Make the MCP login easier

Today `/tripletime login` asks for the user's password, mints a Sanctum token
with curl and saves it to the plugin's `.env` file, after which Claude Code has
to be restarted. Accounts with 2FA can't log in this way at all. Make this
simpler. Check first whether a newer approach has come out since this was
written (December 2026).

Options known so far:

1. **OAuth for the MCP server (preferred).** `laravel/mcp` ships
   `Mcp::oauthRoutes()` (backed by Laravel Passport). It adds the
   `.well-known` OAuth metadata routes and dynamic client registration that
   the MCP spec uses for authorization. Claude Code can then run the login
   itself in the browser from `/mcp`: no password in the chat, no token in a
   file, no restart, and 2FA works because the user logs in on the website.
   - Backend: install Passport next to Sanctum, call `Mcp::oauthRoutes()`,
     and let the `/mcp` route accept Passport tokens as well as the current
     `auth:fortify-sanctum` tokens, so clients without OAuth keep working.
   - Plugin: drop the `headersHelper` from `.mcp.json` (with a headers helper
     Claude Code doesn't fall back to OAuth), and simplify or remove the
     `login`/`logout` subcommands and the token steps in the README.
2. **2FA in the current login flow.** If OAuth isn't feasible, support 2FA in
   `/tripletime login`: when `POST /api/auth/login` returns
   `{"two_factor": true}`, keep its `Temporary-Session-ID` response header,
   ask for the code, and post `code` (or `recovery_code`) plus `device_name`
   to `POST /api/auth/two-factor-challenge` with that header. Only useful
   once users can turn on 2FA in the web app, which they couldn't when this
   was written.
