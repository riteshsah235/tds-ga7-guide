# Q10: Triage a credential in Git history

## What it asks

The page shows a simulated `git log -p` excerpt, newest commit first, and asks for the full hash of the commit that first added the credential, its type (`api_token`, `database_password` or `signing_key`), and the immediate containment action, chosen from revoke, delete or rewrite. Assume the repository was public and the credential was active when it was committed.

## Method

1. Read the log in the order it is printed and find the commit where the credential value first appears. That is the earliest commit in which the line exists, not the commit that later edited, moved or removed it.
2. Classify it from the variable name and the shape of the value:
   - a long random string assigned to a token or API variable is an `api_token`;
   - a connection string or a password field next to a host and user is a `database_password`;
   - a PEM block, a private key file or a value used to sign things is a `signing_key`.
3. Choose the containment action. It is revoke. A credential that reached a public repository is compromised from that moment. Deleting the file, making the repo private or rewriting history does not invalidate it, because anyone who already cloned or read it still holds it. Revoke or rotate first, then clean the history if you want to.

## Traps

- The commit that modified the secret is not the commit that added it. The question asks for the one that first added it.
- Give the full 40 character hash, not the short one a log line prints.
- "Delete the file" and "rewrite history" are the tempting wrong answers. Both leave a live credential in someone else's hands.
- Read the value, not the comment. A comment that says "dummy" or "example" is not evidence.
- A later commit that replaces the line with a placeholder does not undo the exposure.

## Verify before you press Check

- The hash is 40 characters and matches the commit where the line first appears.
- The type word is exactly one of the three options the page offers.
- The action is revoke, and you can say why in one sentence.

If you want to see the shape of the answer on a real repository of your own, `git log -S'<the secret string>' --oneline --reverse` lists every commit where the number of occurrences of that string changed, oldest first, so the first line is the commit that added it.
