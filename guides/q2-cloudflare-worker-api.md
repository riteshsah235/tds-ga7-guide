# Q2: Deploy an API on Cloudflare Workers

## What it asks

Deploy a Worker that meets the rules on your page, then submit its URL. Your page gives you three values: a fragment your Worker's name must contain (like `<YOUR-TAG>`), a code string (like `<YOUR-CODE>`), and an operation. For the range version, the operation is the largest number minus the smallest, rounded down.

The rules that get checked:

- the Worker's name contains your fragment;
- `GET /?nums=4,9,15,2` returns JSON with your code and `"range":13`;
- the response carries a CORS header;
- no redirects, and `/` answers directly with HTTP 200;
- each check sends 10 fresh random lists.

## What you need

A free Cloudflare account. Nothing else.

## Method

1. Sign up, then go to Workers and Pages, Create, Worker. Name it so it contains your fragment, for example `ga7-<YOUR-TAG>-api`. Deploy the hello world.
2. Edit the code and replace it with something like this, with your own code string:

```js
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

    if (!nums) return reply({ code: "<YOUR-CODE>", error: "missing nums" });

    const values = nums
      .split(",")
      .map((v) => Number(v.trim()))
      .filter((v) => Number.isFinite(v));

    if (values.length === 0) return reply({ code: "<YOUR-CODE>", error: "no numbers" });

    const range = Math.floor(Math.max(...values) - Math.min(...values));
    return reply({ code: "<YOUR-CODE>", range });
  },
};
```

3. Deploy. The URL is `https://<worker-name>.<your-subdomain>.workers.dev`. If the subdomain you wanted is taken, change it in the dashboard. The Worker name is what must contain your fragment, not the subdomain.
4. Test it before you submit.

## Traps

- Returning 400 for a bare `/` can fail the "answer `/` directly with HTTP 200" rule. Answer every request with 200 and put the problem in the JSON body.
- Decimals: 1.01 and 1.99 give a range of 0, not 0.98. Floor the result.
- One number, or an empty list, should give 0 rather than NaN.
- Do not add a redirect rule, and do not let a trailing slash turn into a 301.
- The CORS header has to be on every response, error responses included.
- Do not hardcode the sample list. Each check sends 10 new random lists.

## Verify before you press Check

```bash
curl -i "https://<worker>.<subdomain>.workers.dev/?nums=4,9,15,2"
curl -i "https://<worker>.<subdomain>.workers.dev/"
```

Both should return 200, the CORS header should be present, and the first body should contain your code and `"range":13`. Run a few of your own lists through it and compare with a calculator, including a decimal list and a one element list.
