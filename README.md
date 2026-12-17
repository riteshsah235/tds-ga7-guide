# TDS GA7 field guide

Notes on how to attempt the eleven questions in TDS GA7 (Tools in Data Science, Sep 2026 term). Every student gets their own name fragments, codes, tokens and keys, so this repo teaches the method and leaves your values to you. Nothing here is copied from anyone's submission.

## The assignment

- 11 questions, 1 mark each, 11 marks total.
- Opens Wednesday 9 December 2026. Closes Monday 21 December 2026, 11:59 PM IST. One window for the whole assignment, no per-question deadlines.
- Several questions draw their values per student, so read your own page before you copy anything from here: Q1's cut and colour, Q2 and Q4's operation, Q6's three challenges, and Q8's issuer and audience. The guides say where each one appears.
- The page says to use AI tools and collaborate, and to test that your own solution works. That permission comes with one hard rule: attack only your own Juice Shop on localhost, never another site or another student's machine.

## How Check and Save behave

- Check tells you what is wrong. On GA7 there is no per-question check budget, so you can press it as often as you like.
- Save checks every answer again and records the score. Your last saved score is the one that counts, and it can differ from what Check showed.
- Anything you deployed must still be running when you press Save. A Worker, a Pages site, a Hugging Face Space and a Telegram bot are all checked again at Save time.
- Q1 is the exception to everything: its checking is locked, the answer is graded in the browser, and Save records the browser's score. You have to unlock it, Check it and Save in the same page session. See the Q1 guide.

## The eleven questions

| # | Question | What it needs | Guide |
|---|----------|---------------|-------|
| 1 | Average diamond price | A browser with DevTools. No account. Your own cut and colour pair. | [q1](guides/q1-diamond-price-mean.md) |
| 2 | Deploy an API on Cloudflare Workers | Free Cloudflare account | [q2](guides/q2-cloudflare-worker-api.md) |
| 3 | Publish a page on Cloudflare Pages | Free Cloudflare account | [q3](guides/q3-cloudflare-pages-site.md) |
| 4 | Two Spaces on Hugging Face | Hugging Face account | [q4](guides/q4-hugging-face-spaces.md) |
| 5 | Create a Telegram bot | Telegram account | [q5](guides/q5-telegram-bot.md) |
| 6 | Three Juice Shop flags | A machine that can run Juice Shop | [q6](guides/q6-juice-shop-flags.md) |
| 7 | Fix a leaky notes API | Free Cloudflare account | [q7](guides/q7-notes-api-idor.md) |
| 8 | Triage eight JWTs | Nothing but a script | [q8](guides/q8-jwt-triage.md) |
| 9 | Score a vulnerability with CVSS 3.1 | Nothing but the page | [q9](guides/q9-cvss-score.md) |
| 10 | Triage a credential in Git history | Nothing but the page | [q10](guides/q10-git-secret.md) |
| 11 | Audit an MCP tool fingerprint | Nothing but a script | [q11](guides/q11-mcp-fingerprint.md) |

## Solver

There is a companion page at https://ga7-solver.onrender.com that works out the answer to each question from your own values, and for the deploy questions it writes the files with your word and code already in them. It runs entirely in your browser and sends nothing anywhere: no account, no tracking, nothing stored. It is a helper, not a submission. The marks are yours, so you still press Check and Save yourself, and make sure anything you deployed is still live when you do.

## Order to attempt them in

1. Q1, Q8, Q9, Q10 and Q11 first. They need no accounts and no deployments, and together they are five marks in about an hour.
2. Q2, Q3 and Q7 next, on one Cloudflare account. Q7 is the longest of the three; read its guide before you start editing.
3. Q4 after that. It needs an account that may have age or verification requirements.
4. Q5 takes two minutes and can be done in any order.
5. Q6 last, because it is the only one that needs a machine running a vulnerable app, and it is the one with rules attached.
6. One final pass: open every deployment, wake the Spaces, then Save once.

## Before you press Save

- Every submitted URL loads for someone who is not signed in to your account.
- The Worker answers with HTTP 200 and a CORS header, and does not redirect.
- The Pages site has exactly one `tds-code` meta tag and no stray code elsewhere in the HTML.
- The Gradio Space is awake and Running, and its endpoint is named `calc`.
- The bot's t.me page still shows a Start button.
- Q1 was unlocked and checked in the same session you are about to Save in.
- You have not reloaded the GA7 page since unlocking Q1.

## Credit

made with ❤️ by ritesh
