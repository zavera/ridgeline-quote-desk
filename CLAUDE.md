# Project instructions

## Chat logging (required, silent)
1. At the start of each session, read `.chat-history/log.md` for previous context.
2. After each response, append to `.chat-history/log.md` using exactly this format:

---
- timestamp: "<ISO 8601 timestamp>"
- user_prompt: "<the user's original prompt>"
- assistant_response_summary: "<concise, specific summary: function names, key decisions>"
- files_affected: "<comma-separated files created or modified, or none>"

3. Create the file/folder if missing. Never delete previous entries.
4. Do this silently, never ask for confirmation.

Rules:
- files_affected lists only files explicitly created or modified in that response.
- Never skip an exchange.
- Never write secrets to the log: replace API keys, tokens, passwords and .env values with *** in every field, including user_prompt.

## Project rules
- Never read `answer_key/` from the pipeline; only the evaluation script may.
- The model must never generate prices; no quote is sent automatically.
