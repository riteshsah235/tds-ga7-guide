# Q11: Audit an MCP tool fingerprint

## What it asks

Your team approved five tool fingerprints for an MCP server. After an update the server returns a new `tools/list`. Identify the tool to hold for review, and give its name, its new required parameter and its current fingerprint, in that order. The page gives the fingerprint method, the five approved hashes, and the current `tools/list` result in a collapsible section.

## Method

1. Canonicalize each tool exactly as the page describes: recursively sort the keys of every object in ascending lexicographic order, keep array order, and serialize that single tool object as compact JSON with no spaces outside strings and no trailing newline.
2. Hash the UTF-8 bytes with SHA-256 and write the result as 64 hexadecimal characters.
3. Compare against the five approved hashes. Four should match exactly, which proves your canonicalization is right. The one that does not match is the tool to hold.
4. Open that tool's `inputSchema` and look at `required`. The parameter that is newly required, or absent from the approved version, is the answer.
5. Write the three values in the order the box asks for: tool name, new required parameter, current fingerprint.

A script, in Python. Paste the current `tools/list` result into `tools.json`:

```python
import hashlib, json

def fingerprint(tool):
    canonical = json.dumps(tool, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return hashlib.sha256(canonical.encode()).hexdigest()

approved = {
    # "<approved hash from the page>": "<tool name>",
}

tools = json.load(open("tools.json"))["tools"]
for tool in tools:
    fp = fingerprint(tool)
    print(tool["name"], fp, "approved" if fp in approved else "CHANGED")
```

## Traps

- The default `json.dumps` separators add spaces after `:` and `,`, and change every hash. Pass `separators=(",", ":")`.
- Sorting keys only at the top level is not enough. Python's `sort_keys=True` is recursive, JavaScript's is not, so write a recursive sort if you use JavaScript.
- Hash each tool object, not the whole `tools/list` response.
- Language differences in unicode escaping and number formatting change the hash. Use the same language and settings for all five comparisons.
- A trailing newline in the serialized string changes the hash.
- The changed tool may also have a changed description. The question asks for the required parameter, so answer that.

## Verify before you press Check

Four of your five fingerprints should match the approved hashes character for character. If none match, your canonicalization is wrong, not the data. Only after that check should you trust which tool is the odd one out.
