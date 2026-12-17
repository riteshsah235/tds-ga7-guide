# Q10: Triage a credential in Git history

## What it asks

Give the full hash of the commit that first added the credential, its type (`api_token`, `database_password` or `signing_key`), and the immediate containment action, chosen from revoke, delete or rewrite. The page prints a short log excerpt with four commits.

## Method

1. Read the log in the order it is printed and find the commit where the credential value first appears. That is the earliest commit in which the line exists, not the commit that later edited, moved or removed it.
2. Classify it from the variable name and the shape of the value:
   - a long random string assigned to a token or API variable is an `api_token`;
   - a connection string or a password field next to a host and user is a `database_password`;
   - a PEM block, a private key file or a value used to sign things is a `signing_key`.
3. Choose the containment action. It is revoke. A secret that reached a repository is compromised from that moment. Deleting the file, making the repo private or rewriting history does not invalidate the credential, because anyone who already cloned or read it still holds it. Revoke or rotate first, then clean the history if you want to.

## Traps

- The commit that modified the secret is not the commit that added it. The question asks for the one that first added it.
- Give the full 40 character hash, not the short one from the log.
- "Delete the file" and "rewrite history" are the tempting wrong answers. Both leave a live credential in someone else's hands.
- Read the value, not the comment. A comment that says "dummy" or "example" is not evidence.

## Verify before you press Check

- The hash is 40 characters and matches the commit where the line first appears.
- The type word is exactly one of the three options the page offers.
- The action is revoke, and you can say why in one sentence.
