# Q11: Audit an MCP tool fingerprint

## What it asks

An MCP server's `tools/list` output has changed since the last approval. Identify the tool to hold for review, and give its name, its new required parameter and its current fingerprint, in that order. The page gives the fingerprint method, five approved hashes, and the current `tools/list` result in a collapsible section.

## Method

1. Canonicalize each tool in the current list: sort object keys recursively, then serialise as compact JSON with no spaces. Keep array order as it is. Do not add, drop or reformat fields.
2. Hash the canonical string with SHA-256 and print it as hex.
3. Compare against the five approved hashes. Four should match exactly, which proves your canonicalization is right. The one that does not match is the tool to hold.
4. Open that tool's `inputSchema` and look at `required`. The parameter that is newly required, or absent from the approved version, is the answer.
5. Write the three values in the order the box asks for: tool name, new required parameter, current fingerprint.

A script sketch, in Python:

```python
import hashlib, json

def fingerprint(tool):
    canonical = json.dumps(tool, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return hashlib.sha256(canonical.encode()).hexdigest()

approved = {"<hash from the page>": "tool-name", ...}
for tool in tools_list["tools"]:
    print(tool["name"], fingerprint(tool), fingerprint(tool) in approved)
```

## Traps

- The default `json.dumps` separators add spaces after `:` and `,`, and change every hash. Pass `separators=(",", ":")`.
- Sorting keys only at the top level is not enough. Python's `sort_keys=True` is recursive, JavaScript's is not, so write a recursive sort if you use JavaScript.
- Hash each tool object, not the whole `tools/list` response.
- Language differences in unicode escaping and float formatting change the hash. Use the same language and settings for all five comparisons.
- The changed tool may also have a changed description. The question asks for the required parameter, so answer that.

## Verify before you press Check

Four of your five fingerprints should match the approved hashes character for character. If none match, your canonicalization is wrong, not the data. Only after that check should you trust which tool is the odd one out.
