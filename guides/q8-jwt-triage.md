# Q8: Triage eight JWTs

## What it asks

Eight tokens. Each has exactly one problem, or none. Name the reason for each, in order, using one of these words: `valid`, `expired`, `not_yet_valid`, `wrong_audience`, `wrong_issuer`, `bad_signature`, `alg_none`, `missing_exp`.

The policy on the page: HS256 only, `iss` must equal the issuer your page prints, `aud` must equal the audience your page prints, `exp` required and in the future, `nbf` optional and if present must not be in the future, zero clock tolerance, against a reference time the page gives you. The issuer, the audience, the HS256 exercise key and the eight tokens are all printed on the page.

The issuer and audience are yours alone. They are built from your own word, so the policy card might say `https://login.<YOUR-WORD>.example` and `api.<YOUR-WORD>.example`, and they will not match a classmate's page.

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

A script, in Python. Fill in the key, the reference time and the tokens from your page. The issuer and audience it uses are read off the tokens themselves, so you do not have to retype them:

```python
import base64, hashlib, hmac, json
from collections import Counter

def b64d(part):
    return base64.urlsafe_b64decode(part + "=" * (-len(part) % 4))

key = b"<EXERCISE-KEY-FROM-THE-PAGE>"
now = 1797328800  # the reference time from the page, in seconds
tokens = ["<TOKEN-1>", "<TOKEN-2>"]  # and the rest

# iss and aud are yours alone. Leave these as None to take them from the tokens,
# or copy the values from your policy card if you would rather be explicit.
EXPECT_ISS = None
EXPECT_AUD = None

def parts(token):
    header, payload, sig = token.split(".")
    return header, payload, sig, json.loads(b64d(header)), json.loads(b64d(payload))

def signed(token):
    header, payload, sig, h, p = parts(token)
    if h.get("alg") != "HS256":
        return None
    want = hmac.new(key, f"{header}.{payload}".encode(), hashlib.sha256).digest()
    return p if hmac.compare_digest(want, b64d(sig)) else None

good = [p for p in (signed(t) for t in tokens) if p]
def auds(p):
    a = p.get("aud")
    return a if isinstance(a, list) else [a]

iss_ok = EXPECT_ISS or Counter(p.get("iss") for p in good).most_common(1)[0][0]
aud_ok = EXPECT_AUD or Counter(a for p in good for a in auds(p)).most_common(1)[0][0]
print("# checking against iss", iss_ok, "aud", aud_ok)

for token in tokens:
    header, payload, sig, h, p = parts(token)
    if h.get("alg") != "HS256":
        print("alg_none"); continue
    if signed(token) is None:
        print("bad_signature"); continue
    if "exp" not in p:
        print("missing_exp"); continue
    if p["exp"] <= now:
        print("expired"); continue
    if "nbf" in p and p["nbf"] > now:
        print("not_yet_valid"); continue
    if p.get("iss") != iss_ok:
        print("wrong_issuer"); continue
    if aud_ok not in auds(p):
        print("wrong_audience"); continue
    print("valid")
```

Read the first line it prints. If the `iss` and `aud` it guessed are not the ones on your policy card, copy the card's values into `EXPECT_ISS` and `EXPECT_AUD` and run it again.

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

Print a table with one row per token: the header alg, whether the signature verified, and each claim's result. Exactly one problem per token, eight lines of output, eight words in the box. Confirm the `iss` and `aud` line the script prints matches your policy card.
