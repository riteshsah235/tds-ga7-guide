# Q3: Publish a page on Cloudflare Pages

## What it asks

Publish a page that meets the rules on your page, then submit its URL. Your page gives you a word your hostname must contain (like `<YOUR-WORD>`), and a code (like `<YOUR-TDSP-CODE>`).

The rules that get checked:

- the hostname contains your word, and it is the deployment's public Cloudflare hostname;
- the page at `/` has exactly one `<meta name="tds-code" content="...">` tag and no other code of that family;
- no redirects, HTTP 200 at `/`.

A tag inside an HTML comment or a `<script>` does not count, so do not try to be clever with either.

## Method

1. Make a folder with one file, `index.html`, holding exactly one meta tag:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="tds-code" content="<YOUR-TDSP-CODE>">
    <title>GA7 page</title>
  </head>
  <body>
    <h1>GA7 page</h1>
  </body>
</html>
```

2. Deploy it with Cloudflare's CLI, which needs no dashboard clicks:

```bash
npx wrangler login
npx wrangler pages deploy ./site --project-name <YOUR-WORD>-site
```

3. The URL is `https://<YOUR-WORD>-site.pages.dev`. Submit that.

In the dashboard instead: Workers and Pages, Create application, Get started, Drag and drop your files, then enter the project name and drop the folder, then Save and Deploy.

You can also publish the same folder as Workers static assets with `npx wrangler deploy` and submit the `workers.dev` URL, as long as that hostname contains your word.

## Traps

- Exactly one meta tag, and no other occurrence of the code string in the file. Do not add a second meta, a comment or a JavaScript variable with the code in it.
- Do not attach a custom domain. The check looks at the hostname, and `<project>.pages.dev` is the hostname that contains your word.
- Pages serves `index.html` at `/` with 200 by itself. Do not add a `_redirects` file or a redirect rule.
- A preview deployment is not the production URL.
- Your code identifies you. Do not put your email or roll number on the page.

## Verify before you press Check

```bash
curl -s https://<YOUR-WORD>-site.pages.dev/ | grep -o 'TDSP-[A-Z0-9]*' | wc -l
curl -sI https://<YOUR-WORD>-site.pages.dev/ | head -1
```

The first should print 1, the second should show 200 and not 301 or 308. Open the URL in a private window to confirm it is public.
