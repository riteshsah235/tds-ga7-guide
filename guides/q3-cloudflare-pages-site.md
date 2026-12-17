# Q3: Publish a page on Cloudflare Pages

## What it asks

Publish a page that meets the rules on your page, then submit its URL. Your page gives you a fragment your project name must contain, and a code (like `<YOUR-TDSP-CODE>`).

The rules that get checked:

- the hostname contains your fragment;
- the page at `/` has exactly one `<meta name="tds-code" content="...">` and no other code of that family anywhere;
- no redirects, HTTP 200 at `/`.

## Method

1. Make one file, `index.html`, with exactly one meta tag and nothing else that looks like a code:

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

2. In the Cloudflare dashboard go to Workers and Pages, Create, Pages, Upload assets. Name the project so it contains your fragment, for example `ga7-<YOUR-FRAGMENT>-site`. Upload the folder and deploy.
3. The URL is `https://<project-name>.pages.dev`. Submit that.

## Traps

- Exactly one meta tag, and no other occurrence of the code string in the file. Do not put it in a comment, a title, a JavaScript variable or a second meta. The check counts occurrences of the code pattern, not just meta tags.
- Do not attach a custom domain. The check looks at the hostname, and `<project>.pages.dev` is the hostname that contains your fragment.
- Pages serves `index.html` at `/` with 200 by itself. Do not add a `_redirects` file or a redirect rule.
- A preview deployment or a private project is not the same as the production URL.

## Verify before you press Check

```bash
curl -s https://<project>.pages.dev/ | grep -o 'TDSP-[A-Z0-9]*' | wc -l
curl -sI https://<project>.pages.dev/ | head -1
```

The first should print 1, the second should show 200 and not 301 or 308. Open the URL in a private window to confirm it is public.
