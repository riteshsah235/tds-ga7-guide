# Q4: Two Spaces on Hugging Face

## What it asks

Create two public Spaces whose names contain your fragment, then submit both links, one per line.

- The static Space's `index.html` needs exactly one `<meta name="tds-code" content="<YOUR-TDSH-CODE>">`.
- The Gradio Space needs an API endpoint named `calc` that takes text like `4,9,15,2` and returns JSON containing your code and the mean as a whole number, rounded down.
- Both Spaces have to be awake when you Check and Save.

## What you need

A Hugging Face account with a verified email. One warning from December 2026: a free account created that day could not create a Gradio Space. HF's docs say free accounts can host ZeroGPU Spaces only with a verified email and an account older than 30 days. Check the current pricing and Spaces docs before you pay for anything.

## Method

1. Create the static Space: New Space, SDK "Static", a name that contains your fragment such as `ga7-<YOUR-FRAGMENT>-static`, visibility Public. Upload an `index.html` with exactly one meta tag, the same shape as in the Q3 guide but with your TDSH code.
2. Create the Gradio Space: New Space, SDK "Gradio", a name that contains your fragment such as `ga7-<YOUR-FRAGMENT>-gradio`, visibility Public. Replace `app.py` with something like:

```python
import json
import gradio as gr

def calc(text: str) -> str:
    nums = [float(x) for x in text.replace(",", " ").split()]
    mean = int(sum(nums) // len(nums))
    return json.dumps({"code": "<YOUR-TDSH-CODE>", "mean": mean})

demo = gr.Interface(fn=calc, inputs="text", outputs="text", api_name="calc")
demo.launch()
```

3. Submit the two Space links, one per line, in the order the question asks for.

## Traps

- The endpoint must be named `calc`. `api_name="calc"` is what does it. Without that the API path is `/predict` and the check fails.
- Return JSON that contains both your code and the mean. A bare number is not enough.
- Floor the mean, do not round it.
- Both Spaces must be public. A private Space cannot be graded.
- Spaces sleep after a period of inactivity. Open both Spaces in a tab just before you press Check, and again just before Save, so they are Running when the grader calls them.
- The fragment goes in the Space name, not the username.

## Verify before you press Check

- Open each Space in a private window. Both should load without signing in.
- On the Gradio Space, open "Use via API" and call `calc` with `4,9,15,2`. You should get back JSON with your code and `"mean":7`.
- On the static Space, view source and count the meta tag: exactly one.
- Both Spaces show Running, not Sleeping.
