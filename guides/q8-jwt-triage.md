# Q8: Triage eight JWTs

## What it asks

Eight tokens. Each has exactly one problem, or none. Name the reason for each, in order, using one of these words: `valid`, `expired`, `not_yet_valid`, `wrong_audience`, `wrong_issuer`, `bad_signature`, `alg_none`, `missing_exp`.

The policy on the page: HS256 only, issuer must be `https://login.bison.example`, audience must be `api.bison.example`, `exp` required and in the future, `nbf` optional and if present must not be in the future, zero clock tolerance, against a reference time the page gives you. The exercise HS256 key and the eight tokens are printed on the page.

## Method

1. Split each token on `.` and base64url-decode the header and the payload. Add the missing padding and turn `-_` back into `+/`.
2. Check in this order and stop at the first failure:
   - the header `alg` is `none`, or anything other than HS256, gives `alg_none`;
   - the signature does not verify with HMAC-SHA256 over `header.payload` using the exercise key, gives `bad_signature`;
   - no `exp`, gives `missing_exp`;
   - `exp` at or before the reference time, gives `expired`;
   - `nbf` after the reference time, gives `not_yet_valid`;
   - `iss` mismatch, gives `wrong_issuer`;
   - `aud` mismatch, gives `wrong_audience`;
   - otherwise `valid`.
3. Because each token has exactly one problem, a token that passes everything is valid. If one token fails two checks, your order, your key or your decoding is wrong.

A script, in Python. Fill in the key and the tokens from your page:

```python
import base64, hashlib, hmac, json

def b64d(part):
    return base64.urlsafe_b64decode(part + "=" * (-len(part) % 4))

key = b"<EXERCISE-KEY-FROM-THE-PAGE>"
now = 1797328800  # the reference time from the page, in seconds
tokens = ["<TOKEN-1>", "<TOKEN-2>"]  # and the rest

for token in tokens:
    header, payload, sig = token.split(".")
    h = json.loads(b64d(header))
    p = json.loads(b64d(payload))
    if h.get("alg") != "HS256":
        print("alg_none"); continue
    want = hmac.new(key, f"{header}.{payload}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(want, b64d(sig)):
        print("bad_signature"); continue
    if "exp" not in p:
        print("missing_exp"); continue
    if p["exp"] <= now:
        print("expired"); continue
    if "nbf" in p and p["nbf"] > now:
        print("not_yet_valid"); continue
    if p.get("iss") != "https://login.bison.example":
        print("wrong_issuer"); continue
    aud = p.get("aud")
    auds = aud if isinstance(aud, list) else [aud]
    if "api.bison.example" not in auds:
        print("wrong_audience"); continue
    print("valid")
```

Check tells you how many are right and which positions to re-check, not what the answer is.

## Traps

- Base64url decoding without padding fails on most tokens.
- `aud` can be a string or an array. Handle both.
- `exp` and `nbf` are seconds, not milliseconds.
- Zero tolerance means an `exp` equal to the reference time is expired.
- `alg_none` tokens have an empty third part. Do not crash on the split.
- Do not skip the signature check because the claims look right. That is the mistake the question is testing.
- Do not paste the key into a website you do not trust. A local script or a library is enough.

## Verify before you press Check

Print a table with one row per token: the header alg, whether the signature verified, and each claim's result. Exactly one problem per token, eight lines of output, eight words in the box.
