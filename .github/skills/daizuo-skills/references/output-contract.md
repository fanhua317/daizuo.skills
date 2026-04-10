# Output Contract

## Mandatory Format
- Must match regex: ^[a-z]+$
- Exactly one word
- No spaces, punctuation, or markdown
- No explanation text before or after the word

## Decision Fallback
- If no stable keyword can be extracted from context, return: chat

## Mapping Guidance
- Keep the mapped word semantically central to user intent.
- Prefer broad but meaningful words if direct translation is awkward.
- Avoid rare jargon unless the chat clearly focuses on it.
