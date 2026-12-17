# Q4: Two Spaces on Hugging Face

## What it asks

Create two public Spaces whose names contain your word, then submit both links, one per line, in any order.

- The static Space's `index.html` needs exactly one `<meta name="tds-code" content="<YOUR-TDSH-CODE>">` tag and no other code of that family. A tag inside an HTML comment or a `<script>` does not count.
- The Gradio Space needs an API endpoint named `calc` that takes text such as `4,9,15,2` and returns JSON with your code and the mean as a whole number, rounded down.
- The Gradio Space has to be awake when you Check and Save. Free Gradio Spaces sleep when idle and wake when someone opens them, so open yours just before you press Check and again just before Save.

Each check calls `calc` with 5 lists of new random numbers. Both Spaces have to work for the mark, and Check tells you which one failed and why.

## What you need

A Hugging Face account. On the pricing side, the Spaces docs say Static Spaces are free for everyone, while Gradio and Docker Spaces run on compute and need a paid plan to create (PRO for personal accounts), with free personal accounts in good standing still able to host up to 2 Gradio Spaces on ZeroGPU. If your brand new account is refused a Gradio Space, that is the gate you are hitting, so read the current docs and the error HF shows you before you pay for anything.

## Method

1. Create the static Space: New Space, SDK "Static", a name that contains your word such as `<YOUR-WORD>-static`, visibility Public. Upload an `index.html` with exactly one meta tag, the same shape as in the Q3 guide but with your TDSH code.
2. Create the Gradio Space: New Space, SDK "Gradio", a name that contains your word such as `<YOUR-WORD>-gradio`, visibility Public. Replace `app.py` with something shaped like the starter on the page:

```python
import gradio as gr

def calc(nums: str) -> dict:
    values = [float(x) for x in nums.replace(",", " ").split()]
    mean = int(sum(values) // len(values))
    return {"code": "<YOUR-TDSH-CODE>", "mean": mean}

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
- Return a JSON object that contains both your code and the mean, as a number. A bare number is not enough.
- Floor the mean, do not round it.
- Both Spaces must be public. A private Space cannot be graded.
- A sleeping Gradio Space fails the check. Open it in a tab before Check and before Save so it is Running.
- The word goes in the Space name, not the username.
- Your code identifies you. Do not put your email or roll number on either page.

## Verify before you press Check

- Open each Space in a private window. Both should load without signing in.
- On the Gradio Space, open "Use via API" and call `calc` with `4,9,15,2`. You should get back JSON with your code and `"mean":7`.
- On the static Space, view source and count the meta tag: exactly one.
- The Gradio Space shows Running, not Sleeping.
