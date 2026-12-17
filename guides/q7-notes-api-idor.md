# Q7: Fix the leaky notes API

## What it asks

Your page gives you a starter `worker.js` and `wrangler.jsonc` for a small notes API, plus the tokens and notes you will test with. The starter breaks three rules: its authentication, its note access and its preview behaviour. Find the breaks, fix them, deploy with `npx wrangler deploy`, and submit the URL. The hostname must contain your fragment.

This is the heaviest question in the assignment and the one where a partial fix still scores nothing, so read all of it before you edit.

## The behaviour that gets checked

- The owner's token gets 200 with the note as `{id, owner, text}`.
- Another user's token, or a note that does not exist, gets 404 with an identical body in both cases.
- No token, an unknown token, or an Authorization header that is not Bearer gets 401, and the body contains no note content.
- A non-numeric id gets 400 or 404, never 500.
- `/preview` needs a valid Bearer token, and only `https://example.com/` is allowed. Everything else gets 400 or 403 before any fetch happens.

The page says Check runs 12 checks and reports all the failures together, so read the whole list rather than fixing one and re-checking.

## Method

1. Create a Worker, or reuse one, whose deployed hostname contains your fragment. The hostname is `<worker-name>.<subdomain>.workers.dev`, so the Worker name is the easy lever.
2. Authentication first. Map the token to a user id with an exact match. Anything that is not a known Bearer token gets 401 before you touch a note, and the 401 body carries no note text.
3. Access second. Load the note by id, then compare the note's owner with the caller's user id. If the note is missing, or it belongs to someone else, return the same 404 body. Do not return 403 for someone else's note, and do not return a different message for a missing one: the check compares the bodies.
4. Id validation. Test the id with `/^\d+$/` and return 400 or 404 when it fails. Do not rely on `parseInt`, which turns `12abc` into 12.
5. Preview last. Require a valid Bearer token, then parse the target URL and allow only the exact `https://example.com/` origin and path. Compare `protocol`, `host` and `pathname` rather than searching for a substring, and reject before the fetch.
6. Deploy with `npx wrangler deploy` and test all twelve behaviours yourself.

## Traps

- Different 404 bodies for "missing" and "someone else's note" leak existence. Use one constant response object.
- Putting note text in the 401 body. The check looks for note content there.
- Substring checks on the preview URL. `https://example.com.evil.test`, `https://evil.test/?u=https://example.com/` and `https://example.com@evil.test` all pass a substring test and all have to be rejected.
- Following redirects. The Workers runtime rejects `fetch(url, { redirect: "error" })` unless the compatibility flag `fetch_redirect_error` is set, and throws instead. Use `redirect: "manual"` and treat any 3xx response as a failure. This is a real difference from Node, and the same bug class breaks some graders.
- `parseInt("12abc")` is 12, so a numeric check has to be a regex.
- Deploying to a hostname that does not contain your fragment, which fails before any of your fixes are read.

## Verify before you press Check

Run the twelve checks yourself with curl against the deployed URL: the owner's note, another user's token, a missing note, no token, a bad token, a non-Bearer header, a non-numeric id, and the four preview cases (the allowed URL, another host, a lookalike host, no token). Compare the status codes and the bodies, not just the codes.
