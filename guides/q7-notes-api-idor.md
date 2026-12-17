# Q7: Fix the leaky notes API

## What it asks

Your page gives you a starter `worker.js` and `wrangler.jsonc` for a small notes API, plus two tokens and the notes each user owns. The starter breaks three rules: its authentication, its note access and its preview behaviour. Find the breaks, fix them, deploy with `npx wrangler deploy`, and submit the URL. The hostname must contain your word.

This is the heaviest question in the assignment and the one where a partial fix still scores nothing, so read all of it before you edit.

## The behaviour that gets checked

- `GET /notes/<id>` with the owner's token gets 200 and `{"id", "owner", "text"}`.
- The same request with someone else's token, or for a note that does not exist, gets 404 and the same response body in both cases, so the API does not reveal which ids exist.
- No Authorization header, an unknown token, or a scheme other than Bearer gets 401 without any note content.
- An id that is not a number, such as `/notes/abc`, gets 400 or 404, never a server error.
- `GET /preview?url=<url>` without a valid Bearer token gets 401.
- `/preview` with the approved URL `https://example.com/` gets 200 and `{"status": 200}`, the status of the fetched page.
- `/preview` with any other URL, or a missing or malformed value, gets 400 or 403 before any fetch happens.

Check runs 12 checks and reports all the failing ones together, so read the whole list rather than fixing one and re-checking.

## Method

1. Create a Worker, or reuse one, whose deployed hostname contains your word. The hostname is `<worker-name>.<subdomain>.workers.dev`, so the Worker name is the easy lever.
2. Authentication first. Map the token to a user id with an exact match. Anything that is not a known Bearer token gets 401 before you touch a note, and the 401 body carries no note text.
3. Access second. Load the note by id, then compare the note's owner with the caller's user id. If the note is missing, or it belongs to someone else, return the same 404 body. Do not return 403 for someone else's note, and do not return a different message for a missing one: the check compares the bodies.
4. Id validation. Test the id with `/^\d+$/` and return 400 or 404 when it fails. Do not rely on `parseInt`, which turns `12abc` into 12.
5. Preview last. Require a valid Bearer token, then parse the target URL and allow only the exact `https://example.com/` origin and path. Compare `protocol`, `host` and `pathname` rather than searching for a substring, and reject before the fetch.
6. Deploy with `npx wrangler deploy` and test all twelve behaviours yourself.

A Hugging Face Space whose name contains your word also works if you would rather write the API in Python, and the page accepts its `hf.space` URL.

## Traps

- Different 404 bodies for "missing" and "someone else's note" leak existence. Use one constant response object.
- Putting note text in the 401 body. The check looks for note content there.
- Substring checks on the preview URL. `https://example.com.evil.test`, `https://evil.test/?u=https://example.com/` and `https://example.com@evil.test` all pass a substring test and all have to be rejected.
- Following redirects. The Workers runtime rejects `fetch(url, { redirect: "error" })` unless the compatibility flag `fetch_redirect_error` is set, and throws instead. Use `redirect: "manual"` and treat any 3xx response as a failure. This is a real difference from Node, and the same bug class breaks some graders.
- `parseInt("12abc")` is 12, so a numeric check has to be a regex.
- A fix that locks the owner out of their own note fails too.
- Deploying to a hostname that does not contain your word, which fails before any of your fixes are read.

## Verify before you press Check

Run the twelve checks yourself with curl against the deployed URL: the owner's note, another user's token, a missing note, no token, a bad token, a non-Bearer header, a non-numeric id, and the preview cases (the allowed URL, another host, a lookalike host, no token). Compare the status codes and the bodies, not just the codes. A rejected request should cause no outbound fetch at all.
