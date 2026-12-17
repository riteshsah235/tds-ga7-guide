# Q2: Deploy an API on Cloudflare Workers

## What it asks

Deploy a Worker that meets the rules on your page, then submit its URL. Your page gives you three values: a word your hostname must contain (like `<YOUR-WORD>`), a code string (like `<YOUR-CODE>`), and an operation.

The rules that get checked:

- the hostname contains your word, e.g. `https://<YOUR-WORD>-api.<your-subdomain>.workers.dev`;
- `GET /?nums=4,9,15,2` returns JSON with your code and the operation's value as a whole JSON number (13, not 13.0 and not "13");
- the response carries `Access-Control-Allow-Origin: *` or echoes the request's `Origin`;
- no redirects, and `/` answers directly with HTTP 200;
- each check sends 10 lists of new random numbers, and only the URL's origin is used.

## Your operation

The operation is printed on your page, and it is one of seven. The JSON key is the operation name, and the value is the operation's result floored to a whole number:

| Operation | What it computes |
|-----------|------------------|
| `sum` | the sum of the numbers |
| `max` | the largest number |
| `min` | the smallest number |
| `range` | the largest number minus the smallest number |
| `mean` | the arithmetic mean |
| `count_even` | how many of the numbers are even |
| `sum_of_squares` | the sum of the squares of the numbers |

So if your page says `sum`, `GET /?nums=4,9,15,2` must return `{"code":"<YOUR-CODE>","sum":30}`. If it says `mean`, the same request returns `{"code":"<YOUR-CODE>","mean":7}`. The key is always the operation's name, never the word `value` or `result`.

## What you need

A free Cloudflare account. The free plan is enough.

## Method

1. Sign up. Cloudflare's own CLI does the rest.
2. Make a folder with two files. `wrangler.jsonc`:

```jsonc
{
  "name": "<YOUR-WORD>-api",
  "main": "src/index.js",
  "compatibility_date": "2026-12-01"
}
```

3. And `src/index.js`. Change `OP` and the code string, nothing else:

```js
const OP = "range"; // the operation your page names: sum, max, min, range, mean, count_even, sum_of_squares
const CODE = "<YOUR-CODE>";

const ops = {
  sum: (v) => v.reduce((a, b) => a + b, 0),
  max: (v) => Math.max(...v),
  min: (v) => Math.min(...v),
  range: (v) => Math.max(...v) - Math.min(...v),
  mean: (v) => v.reduce((a, b) => a + b, 0) / v.length,
  count_even: (v) => v.filter((x) => x % 2 === 0).length,
  sum_of_squares: (v) => v.reduce((a, b) => a + b * b, 0),
};

export default {
  async fetch(request) {
    const url = new URL(request.url);
    const nums = url.searchParams.get("nums");
    const headers = {
      "content-type": "application/json",
      "access-control-allow-origin": "*",
    };
    const reply = (body) =>
      new Response(JSON.stringify(body), { status: 200, headers });

    if (!nums) return reply({ code: CODE, error: "missing nums" });

    const values = nums
      .split(",")
      .map((v) => Number(v.trim()))
      .filter((v) => Number.isFinite(v));

    if (values.length === 0) return reply({ code: CODE, error: "no numbers" });

    return reply({ code: CODE, [OP]: Math.floor(ops[OP](values)) });
  },
};
```

4. Deploy:

```bash
npx wrangler login
npx wrangler deploy
```

5. The URL is `https://<name>.<your-subdomain>.workers.dev`, where `<name>` is the `name` field above. If the subdomain you wanted is taken, change it in the dashboard. The hostname has to contain your word, and the Worker name is the easy way to guarantee that.
6. Test it before you submit.

The dashboard also works: Workers and Pages, Create application, then the Workers option, then paste the same code into the editor and deploy.

## Traps

- The JSON key must be the operation name. A `value` or `result` key is a failed check even when the number is right.
- Returning 400 for a bare `/` can fail the "answer `/` directly with HTTP 200" rule. Answer every request with 200 and put the problem in the JSON body.
- Floor the value. The page's own example floors: 1.01 and 1.99 give 0 for range, and the same floor applies to a mean of 1.5, which becomes 1.
- One number, or an empty list, should give 0 rather than NaN. `max` and `min` on a single number are that number.
- Do not add a redirect rule, and do not let a trailing slash turn into a 301.
- The CORS header has to be on every response, error responses included.
- Do not hardcode the sample list. Each check sends 10 new random lists.
- Your code identifies you. Do not put your email or roll number in the page or the code.

## Verify before you press Check

```bash
curl -i "https://<YOUR-WORD>-api.<your-subdomain>.workers.dev/?nums=4,9,15,2"
curl -i "https://<YOUR-WORD>-api.<your-subdomain>.workers.dev/"
```

Both should return 200, the CORS header should be present, and the first body should contain your code and the right key. Run a few lists of your own through it and compare with a calculator, including a decimal list, a one element list and an even/odd mix if your operation is `count_even`.
