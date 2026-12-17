# Q6: Capture three Juice Shop flags

## What it asks

Run OWASP Juice Shop 20.5.0 with `NODE_ENV=ctf` and the CTF key printed on your page, then solve the three challenges your own question names and copy their flags.

The three challenges are not the same for every student. The page draws one challenge from each of three groups, so read your own question before you start. Here are all nine, with the page's own wording:

| Group | Challenge | What the page asks for |
|-------|-----------|------------------------|
| A | Confidential Document | Access a confidential document. |
| A | Exposed Metrics | Find the endpoint that serves usage data to be scraped by a popular monitoring system. |
| A | Error Handling | Provoke an error that is neither very gracefully nor consistently handled. |
| B | Login Admin | Log in with the administrator's user account. |
| B | Password Strength | Log in with the administrator's credentials without changing them or using SQL injection. |
| B | View Basket | View another user's shopping basket. |
| C | Forged Feedback | Post some feedback in another user's name. |
| C | Database Schema | Exfiltrate the entire DB schema definition via SQL injection. |
| C | User Credentials | Retrieve a list of all user credentials via SQL injection. |

Flags are 40 hexadecimal characters, one per line. A `Challenge name: flag` label is fine. The grader checks that each flag matches your assigned key and your assigned challenges.

The rules of engagement on the page are part of the question: attack only your own shop on localhost, never another site or another student's machine.

## Setup

With Docker, which is the fastest route:

```bash
docker run -d -p 3000:3000 -e NODE_ENV=ctf -e CTF_KEY=<YOUR-CTF-KEY> bkimminich/juice-shop:v20.5.0
```

Without Docker:

```bash
git clone --depth 1 --branch v20.5.0 https://github.com/juice-shop/juice-shop
cd juice-shop
npm install
NODE_ENV=ctf CTF_KEY=<YOUR-CTF-KEY> npm start
```

Keep the key exactly as the page prints it: no spaces, no new line. Then open `http://localhost:3000` and go to the Score Board at `/#/score-board`.

## Where each challenge is solved

- **Confidential Document.** A confidential file is served from the shop's own static file area. Browse the files the shop offers and open the one that is not meant to be public.
- **Exposed Metrics.** The shop exposes a metrics endpoint for monitoring. Request it directly at the root of the site and read the usage data it returns.
- **Error Handling.** The app's own rule is that the challenge fires when a request makes the server throw and the error handler answers with a status it should not (a 500 with a stack trace, or a 200 on an error). Send a JSON body with a field of the wrong type to an API endpoint, or tamper with a URL parameter the server parses as a number, and watch the Network tab for a 500.
- **Login Admin.** The login form builds its query from what you type. The classic injection in the email field logs you in as the first user in the table without knowing the password.
- **Password Strength.** The seeded administrator account is `admin@juice-sh.op` with password `admin123`. A normal login, no injection. The challenge unlocks when the app sees the admin password is the default one.
- **View Basket.** Baskets are numbered. With your own token, ask for a basket id that is not yours and see whether the shop answers.
- **Forged Feedback.** The feedback API trusts the user id in the request body. Post feedback with someone else's id in it.
- **Database Schema.** The product search is injectable. Union a query against the database's own schema table to read the table definitions.
- **User Credentials.** The same product search injection, unioned against the users table, returns every email and password hash:

```
GET /rest/products/search?q=qwert')) UNION SELECT id,email,password,'4','5','6','7','8','9' FROM Users--
```

URL-encode it and read the JSON response.

If one of your three fights you, the flag is computable. In CTF mode a flag is HMAC-SHA1 of the challenge name with the CTF key, as hex, 40 characters. The page itself says a flag can be calculated from those two public values, so this is within the rules. The names must match the shop's exactly: `Confidential Document`, `Exposed Metrics`, `Error Handling`, `Login Admin`, `Password Strength`, `View Basket`, `Forged Feedback`, `Database Schema`, `User Credentials`.

```python
import hashlib, hmac
key = b"<YOUR-CTF-KEY>"
for name in ["<YOUR-CHALLENGE-1>", "<YOUR-CHALLENGE-2>", "<YOUR-CHALLENGE-3>"]:
    print(name, hmac.new(key, name.encode(), hashlib.sha1).hexdigest())
```

The lab setup page also has a `flags.py` script that prints every flag you have earned on your own shop.

## Traps

- Solving the three challenges from this page instead of the three in your own question earns nothing. Read your question first.
- Version matters. The challenges and the seeded data come from 20.5.0.
- Without `NODE_ENV=ctf` the app runs in normal mode and generates no flags.
- `admin123` is only the admin password on a fresh database. If you changed it, start a fresh container.
- A flag from someone else's key does not match. Copy the flag your own shop shows, not one from a blog post.
- Your shop is a target you run on purpose. Keep it on localhost.

## Verify before you press Check

- The three challenge names in your answers are the three your question names, one from each group.
- Each line is 40 hexadecimal characters.
- The three lines are distinct.
- The Score Board shows all three as solved.
- You ran the shop on localhost, as the rules require.
