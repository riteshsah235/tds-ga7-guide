# Q1: Average diamond price

## What it asks

One number box. "What is the mean price of diamonds with cut = `<cut>` and color = `<color>`? Round down to a whole number." The cut and the colour are printed in your own question, so substitute your own pair for those two placeholders.

The data is the `diamonds.csv` linked on the question (the seaborn dataset, about 54,000 rows). The note under the box says: "Checking is locked each time the page loads. Unlock it with the browser's debugger, then Check. Stuck? Explore the validation with CDP."

## Read your own filter first

The cut and the colour are not the same for every student. The page draws them from a seed built from your account, so your question might say Ideal and I, Premium and D, or any other pair. Compute against the pair printed in your question, not against someone else's.

One common draw is cut = Ideal and color = I, which gives:

- 2,093 matching rows out of 53,940
- mean price 4451.970377448638
- rounded down: **4451**

For any other pair, compute it yourself:

```python
import csv
rows = list(csv.DictReader(open("diamonds.csv")))
sel = [float(r["price"]) for r in rows if r["cut"] == "Ideal" and r["color"] == "I"]
print(len(sel), sum(sel) / len(sel), int(sum(sel) // len(sel)))
# 2093 4451.970377448638 4451
```

Change `"Ideal"` and `"I"` to the pair your page shows. The check does the same sum and floor on the browser side, so any correct value for your pair passes.

## Why the Check button refuses

The question's answer function starts with a guard:

```js
if (c)
  throw new Error("Not checked: checking is still locked. Unlock it in the debugger, then Check again.")
```

`c` is a variable inside the closure that builds the question. It is set to `true` when the page loads and reset on every reload. It is not on `window`, not on any element, not in `localStorage` or `sessionStorage`, and the module does not export it. That is the whole point of the question: page-context JavaScript can read everything around it but cannot reach a closure local. A debugger can, because when execution pauses inside that function, `c` is in scope and you can edit it.

So there is no script to paste. Anyone who tells you there is one is guessing.

## Unlock it in Chrome

1. Open the GA7 page in Chrome or Edge.
2. Press F12, then open the Sources tab.
3. Press Ctrl+Shift+F and search for `checking is still locked`.
4. Click the file in the results. Find the line `if (c)` above the throw.
5. Click the gutter to the left of that line, on the line number, so a blue dot appears. Or click the line and press Ctrl+B.
6. Go back to the page and press Check on Q1. Chrome freezes on that line and the right panel stops saying "Not paused".
7. Type `c=false` in the Console and press Enter. If the Console will not take typing, use the Scope panel on the right instead: open Local or Closure, find the row named `c`, double click the value `true`, type `false`, press Enter.
8. Resume. Use Ctrl+Backslash, or the blue play triangle at the top of the Sources panel. F8 does the same thing when the laptop lets F8 reach the browser; on many laptops it is a media key.
9. The check carries on past the guard, fetches the CSV, computes the floor of the mean and compares it with the box. The question should now show as correct.

If the breakpoint will not stick, breakpoints may be switched off. Ctrl+F8 toggles them, or click the breakpoint toggle icon at the top right of the Sources panel, next to the cog.

## The other route: pause on the throw

If you cannot get the breakpoint to set, pause on the exception instead:

1. In the Sources panel, open the right sidebar and tick "Pause on caught exceptions".
2. Press Check. Chrome stops on the `throw` itself, inside the closure.
3. Type `c=false` in the Console and press Enter.
4. Resume.
5. Press Check again. This time it runs straight through and grades the number in the box.

## If you script it: CDP

The page's "explore the validation with CDP" hint points at the same operation through the DevTools Protocol, for people driving a browser from code:

- `Debugger.setBreakpointByUrl` on the line that throws, or `Debugger.setPauseOnExceptions` with state `all`;
- press Check;
- when the `Debugger.paused` event arrives, `Debugger.evaluateOnCallFrame` with the expression `c=false` on the top call frame;
- `Debugger.resume`;
- press Check again.

`Runtime.evaluate` alone will not work, because it evaluates in the page's global scope, not inside the paused closure. That difference is what the question is teaching.

## Why the lock also costs you the mark

The answer is graded in the browser, and Save sends the browser's score for this question. Save with the lock still on and the question scores 0 even though the right number is in the box. The right sequence is: unlock, Check, then Save, without reloading in between.

## Traps

- Reloading after unlocking re-locks the question. Unlock and Save in one session.
- Pressing Save while locked records 0 for Q1.
- If you see "Enter a whole number.", the value is not an integer yet, so the lock has not even been reached. The check wants a whole number, no decimals.
- Setting `c=false` before the breakpoint is hit does nothing, because the closure does not exist yet.
- The question says round down, not round. 4451.97 becomes 4451, not 4452.
- Using someone else's cut and colour pair gives you someone else's number.

## Verify before you press Check

- The cut and colour in the box's question match the ones you filtered on.
- The box contains a whole number.
- The breakpoint is on the `if (c)` line, and the pause actually happened.
- After resuming, the page shows Q1 as correct.
- You have not reloaded since unlocking.
