---
name: english-new
version: 1.0.0
description: Learn a new English vocabulary word. Explains the word, writes two very simple example sentences that show how to use it, and saves it to the vocabulary list via the english-practice MCP server. Invoke with /english-tutor-plugin:english-new <word>, e.g. /english-new tunnel.
argument-hint: <new word or short phrase>
allowed-tools:
  - mcp__plugin_english-tutor-plugin_english-practice__save_vocabulary
---

# english-new

The user met a new English word (given as the argument) and wants to understand how to use it.
Explain it briefly, write two very simple example sentences, save it through the
`english-practice` MCP server, then reply in the fixed format below.

## Steps

1. **Prepare the entry.**
   - `word`: the word in its base (dictionary) form, lowercase: `tunnels` → `tunnel`, `went` → `go`. Fix an obvious typo and use the corrected spelling. A short fixed phrase or phrasal verb (`give up`, `look forward to`) is kept whole.
   - `part_of_speech`: `noun`, `verb`, `adjective`, `adverb`, `preposition`, `conjunction`, `pronoun`, `phrase` or `phrasal verb`. If the word has several, pick the most common one.
   - `meaning`: the most common meaning in 繁體中文, a few words only (e.g. `隧道`). If a second meaning is very common, add it after `；`.
   - `examples`: **exactly two** sentences. Rules:
     - Very simple: 5 to 10 words each, present or simple past tense, only everyday A1–A2 words around the target word, so the new word is the only hard part.
     - Each sentence uses the target word (an inflected form such as `tunnels` or `borrowed` is fine) and shows its meaning from context.
     - The two sentences show two different everyday situations, not the same pattern twice. If you added a second meaning, the second sentence may use it.
     - Each has a natural 繁體中文 `translation`.

2. **Call `save_vocabulary`** with `word`, `part_of_speech`, `meaning` and `examples` (each item: `sentence`, `translation`). Saving a word that already exists replaces its meaning and examples; that is fine.

3. **Reply** in exactly this format, labels in 繁體中文:

```
單字：<word>（<part_of_speech>）
意思：<meaning>
例句：
1. <sentence 1>
   <translation 1>
2. <sentence 2>
   <translation 2>
```

   - After the block, add one short line: `已儲存到單字表（id <vocabulary_id>）`.
   - Nothing else. No preamble, no extra tips, no pronunciation guide unless the user asks.

## Edge cases

- The argument is empty: ask the user which word they want to learn and stop. Do not call any tool.
- Several words separated by spaces or commas that are not one phrase (`tunnel bridge`): handle each word in turn (one `save_vocabulary` call and one reply block per word).
- The input is not an English word or phrase (Chinese, code, a URL, a whole sentence): say so in one line and stop. Do not save. For a whole sentence, suggest `/english-check`.
- The word does not exist and you cannot tell what was meant: say so in one line and stop. Do not save.
- `save_vocabulary` returns an error: still show the reply block, then show the error message as-is and tell the user the backend may not be running (`docker compose up -d`) or may not be updated to a version with the vocabulary tools.
