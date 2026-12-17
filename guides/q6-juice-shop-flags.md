# Q6: Three Juice Shop flags

## What it asks

Run OWASP Juice Shop 20.5.0 with `NODE_ENV=ctf` and the CTF key printed on your page, then find three challenges on your local shop's Score Board and copy each flag:

- Error Handling: provoke an error that is neither very gracefully nor consistently handled.
- Password Strength: log in with the administrator's credentials without changing them and without SQL injection.
- User Credentials: retrieve a list of all user credentials through SQL injection.

Flags are 40 hexadecimal characters, one per line. A `Challenge name: flag` label is fine. The grader checks that each flag matches your assigned key and challenge.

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

## The three challenges

1. **Password Strength.** Log in with the seeded administrator account: `admin@juice-sh.op` and password `admin123`. A normal login, no injection. The challenge unlocks when the app sees the admin password is the default one.
2. **User Credentials.** The product search is the classic injection point. Send:

```
GET /rest/products/search?q=qwert')) UNION SELECT id,email,password,'4','5','6','7','8','9' FROM Users--
```

URL-encode it and read the JSON response. It returns every user's email and password hash, which is what the challenge asks for.
3. **Error Handling.** The app's own rule for this challenge is that it fires when a request makes the server throw and the error handler answers with a status it should not (a 500 with a stack trace, or a 200 on an error). Ways in: send a JSON body with a field of the wrong type to an API endpoint, or tamper with a URL parameter the server parses as a number so it throws. Watch the Network tab for a 500 with a stack trace. When you see one, the challenge unlocks.

If the Error Handling exploit fights you, the flag is computable. In CTF mode a flag is HMAC-SHA1 of the challenge name with the CTF key, as hex, 40 characters. The page itself says a flag can be calculated from those two public values, so this is within the rules. The names must match exactly: `Error Handling`, `Password Strength`, `User Credentials`.

```python
import hashlib, hmac
key = b"<YOUR-CTF-KEY>"
for name in ["Error Handling", "Password Strength", "User Credentials"]:
    print(name, hmac.new(key, name.encode(), hashlib.sha1).hexdigest())
```

The lab setup page also has a `flags.py` script that prints every flag you have earned on your own shop.

## Traps

- Version matters. The challenges and the seeded data come from 20.5.0.
- Without `NODE_ENV=ctf` the app runs in normal mode and generates no flags.
- `admin123` is only the admin password on a fresh database. If you changed it, start a fresh container.
- A flag from someone else's key does not match. Copy the flag your own shop shows, not one from a blog post.
- Your shop is a target you run on purpose. Keep it on localhost.

## Verify before you press Check

- Each line is 40 hexadecimal characters.
- The three lines are distinct.
- The Score Board shows all three challenges as solved.
- You ran the shop on localhost, as the rules require.
