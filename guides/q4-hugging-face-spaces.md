# Q4: Two Spaces on Hugging Face

## What it asks

Create two public Spaces whose names contain your word, then submit both links, one per line, in any order.

- The static Space's `index.html` needs exactly one `<meta name="tds-code" content="<YOUR-TDSH-CODE>">` tag and no other code of that family. A tag inside an HTML comment or a `<script>` does not count.
- The Gradio Space needs an API endpoint named `calc` that takes text such as `4,9,15,2` and returns JSON with your code and the value of your operation, as a whole number rounded down.
- The Gradio Space has to be awake when you Check and Save. Free Gradio Spaces sleep when idle and wake when someone opens them, so open yours just before you press Check and again just before Save.

Each check calls `calc` with 5 lists of new random numbers. Both Spaces have to work for the mark, and Check tells you which one failed and why.

## Your operation

Your page names one of seven operations. The JSON key is the operation's name, and the value is its result floored to a whole number:

| Operation | What it computes |
|-----------|------------------|
| `sum` | the sum of the numbers |
| `max` | the largest number |
| `min` | the smallest number |
| `range` | the largest number minus the smallest number |
| `mean` | the arithmetic mean |
| `count_even` | how many of the numbers are even |
| `sum_of_squares` | the sum of the squares of the numbers |

If your page says `mean`, `4,9,15,2` returns `{"code":"<YOUR-TDSH-CODE>","mean":7}`. If it says `sum`, the same input returns `{"code":"<YOUR-TDSH-CODE>","sum":30}`.

## What you need

A Hugging Face account. Static Spaces are free for everyone. The Gradio Space runs on ZeroGPU, and HF's ZeroGPU docs set two conditions on free hosting: a verified email, and an account older than 30 days. An account that meets both can host up to 2 ZeroGPU Spaces. An account that misses either one is refused when it creates the Space, so a new account cannot host this Space until it is 30 days old. PRO raises the limit to 10 ZeroGPU Spaces. ZeroGPU is Gradio-only, so the static Space is not affected by any of this. The conditions are in the [ZeroGPU docs](https://huggingface.co/docs/hub/spaces-zerogpu).

## Method

1. Create the static Space: New Space, SDK "Static", a name that contains your word such as `<YOUR-WORD>-static`, visibility Public. Upload an `index.html` with exactly one meta tag, the same shape as in the Q3 guide but with your TDSH code.
2. Create the Gradio Space: New Space, SDK "Gradio", a name that contains your word such as `<YOUR-WORD>-gradio`, visibility Public. Replace `app.py` with this, changing `OP` and the code string:

```python
import gradio as gr

OP = "mean"  # the operation your page names: sum, max, min, range, mean, count_even, sum_of_squares
CODE = "<YOUR-TDSH-CODE>"

def calc(nums: str) -> dict:
    v = [float(x) for x in nums.replace(",", " ").split()]
    ops = {
        "sum": lambda: sum(v),
        "max": lambda: max(v),
        "min": lambda: min(v),
        "range": lambda: max(v) - min(v),
        "mean": lambda: sum(v) / len(v),
        "count_even": lambda: sum(1 for x in v if x % 2 == 0),
        "sum_of_squares": lambda: sum(x * x for x in v),
    }
    return {"code": CODE, OP: int(ops[OP]())}

gr.Interface(fn=calc, inputs="text", outputs="json", api_name="calc").launch()
```

3. Submit the two Space links, one per line.

The `hf` CLI does the same job from a terminal, if you prefer commands:

```bash
hf auth login
hf repos create <YOUR-WORD>-app --type space --sdk gradio
hf upload <your-username>/<YOUR-WORD>-app app.py --repo-type space
```

Use `--sdk static` and upload `index.html` for the static Space.

## Traps

- The endpoint must be named `calc`. `api_name="calc"` is what does it. Without that the API path is `/predict` and the check fails.
- The JSON key must be the operation name. A `value` or `result` key is a failed check even when the number is right.
- Return a JSON object that contains both your code and the floored number.
- Floor the value, do not round it.
- Both Spaces must be public. A private Space cannot be graded.
- A sleeping Gradio Space fails the check. Open it in a tab before Check and before Save, and wait for it to finish loading until the page shows Running: a cold Space that is still starting when you press Save fails the check.
- The word goes in the Space name, not the username.
- Your code identifies you. Do not put your email or roll number on either page.

## Verify before you press Check

- Open each Space in a private window. Both should load without signing in.
- On the Gradio Space, open "Use via API" and call `calc` with `4,9,15,2`. You should get back JSON with your code and the right key.
- On the static Space, view source and count the meta tag: exactly one.
- The Gradio Space shows Running, not Sleeping.


