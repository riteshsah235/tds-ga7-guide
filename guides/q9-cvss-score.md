# Q9: Score a vulnerability with CVSS 3.1

## What it asks

Write the vector string using the eight base metrics, work out the base score to one decimal place, and give the severity rating. The page gives each metric as a plain statement about one specific bug.

## Method

1. Map each statement to its metric value:
   - Attack Vector: Network `AV:N`, Adjacent `AV:A`, Local `AV:L`, Physical `AV:P`.
   - Attack Complexity: Low `AC:L`, High `AC:H`.
   - Privileges Required: None `PR:N`, Low `PR:L`, High `PR:H`.
   - User Interaction: None `UI:N`, Required `UI:R`.
   - Scope: Unchanged `S:U`, Changed `S:C`.
   - Confidentiality, Integrity, Availability: High `C:H`, Low `C:L`, None `C:N`, and the same for I and A.
2. Write the vector in the fixed order the page shows: `CVSS:3.1/AV:x/AC:x/PR:x/UI:x/S:x/C:x/I:x/A:x`.
3. Score it. With C, I and A as 0.56, 0.22 and 0 for High, Low and None:
   - `ISS = 1 - (1-C)(1-I)(1-A)`
   - unchanged scope: `Impact = 6.42 x ISS`
   - changed scope: `Impact = 7.52 x (ISS - 0.029) - 3.25 x (ISS - 0.02)^15`
   - `Exploitability = 8.22 x AV x AC x PR x UI`, with AV 0.85/0.62/0.55/0.2, AC 0.77/0.44, UI 0.85/0.62, and PR 0.85/0.62/0.27 for unchanged scope or 0.85/0.68/0.50 for changed scope.
   - unchanged: `Base = Roundup(Min(Impact + Exploitability, 10))`
   - changed: `Base = Roundup(Min(1.08 x (Impact + Exploitability), 10))`
4. Roundup means round up to one decimal place, a ceiling, not a normal round. CVSS always rounds up.
5. Rating bands: None 0, Low 0.1 to 3.9, Medium 4.0 to 6.9, High 7.0 to 8.9, Critical 9.0 to 10.0.

A worked example with different numbers from yours: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`. ISS is `1 - 0.44^3 = 0.9148`, impact is `6.42 x 0.9148 = 5.873`, exploitability is `8.22 x 0.85 x 0.77 x 0.85 x 0.85 = 3.887`. The sum is 9.760, which rounds up to 9.8, Critical.

## Traps

- The Privileges Required weights depend on Scope. Using the unchanged-scope numbers on a changed-scope vector is the most common error.
- Roundup is a ceiling. 7.245 becomes 7.3, not 7.2.
- Keep the metric order. A vector with the right values in the wrong order is a wrong answer.
- Give the score to one decimal place, and give the rating word as well. The box asks for vector, score and rating.
- A changed scope changes both the Impact term and the final multiplier.

## Verify before you press Check

Recompute the score once by hand and once with a script, and confirm the two agree. Check that the rating word matches the band your score falls in. Read your vector back against the eight statements on the page, one metric at a time. Check tells you which of the three parts is wrong, so a failure tells you where to look.
