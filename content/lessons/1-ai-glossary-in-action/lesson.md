# Free Intro — "AI Glossary in Action"
<!-- total: 60 -->
<!-- time: 1 -->

> 10 essential AI terms. Each one defined in plain English, then shown live. No slide walls — by the end, attendees can read any AI post or thread without bouncing on vocabulary.

**Format:** In-person or online (in-person is better for kickoff meetups)
**Duration:** ~60 min
**Audience:** Mixed-skill — beginners welcome, technical folks still get value
**Cost:** Free

---

## Opening — 3 min

> "If you've tried reading anything about AI in the last year, you've hit a wall of vocabulary — tokens, RAG, MCP, context windows, agents. Tonight we're going to walk through the 10 most common terms, and instead of just defining them, I'll show you each one live. By the end you'll be able to read any AI post without getting lost."

---

## The 10 terms — 2 min

The arc: **the model and its dials (LLM, token, temperature, system prompt) → extending it (context window, RAG) → giving it hands (tool use, MCP, agent) → the caveat (hallucination).**

---

### 1. LLM (Large Language Model) — 5 min
**Plain English:** A model that predicts the next token, one at a time, until it stops.

**Demo:** Open claude.ai. Type half a sentence: *"The capital of France is"*. Watch it complete. Then *"Write a haiku about Tuesday."* Same machinery, different output.

---

### 2. Token / tokenization — 5 min
**Plain English:** The unit of text the model reads — usually a chunk of a word, not a whole word.

**Demo:** Open a tokenizer. Paste 4 strings in this order:
- `"Hello, world."`
- `"tokenization"` (the word itself splits into ~3-4 tokens)
- `1234` vs `1,234` (one token vs three)
- A short sentence in Spanish or Japanese (2-3× more tokens than English)

**Numbers worth knowing:** Erman Taylan's [LinkedIn post](https://www.linkedin.com/posts/etaylan_ai%C4%B1nt%C3%BCrk%C3%A7e-yerine-i%CC%87ngilizce-yazd%C4%B1%C4%9F%C4%B1n%C4%B1zda-activity-7455593587867619336-WgIM/) measured **Claude using ~2.07× more tokens for Turkish than English** (ChatGPT ~1.36×). Cause cited: Turkish is agglutinative; tokenizers are optimized for English. Same dynamic for Spanish, Japanese, Arabic — every non-English speaker is paying a hidden tokenizer tax.

![Tokenization overhead by language — OpenAI vs Anthropic](assets/images/tokenization-overhead-by-language.jpeg)
*Every non-English speaker is paying a hidden tokenizer tax — and the tax varies wildly by language.*

![Tokenization overhead by provider × language](assets/images/tokenization-overhead-by-provider.jpeg)
*Same pattern across every major provider × 10 languages — it's not just an Anthropic thing, but Claude's tokenizer is the most aggressive on agglutinative languages (Turkish 2.07×, Korean 2.59×, Arabic 2.74×, Hindi 3.11×).*

---

### 3. Temperature — 5 min
**Plain English:** Randomness dial. 0 = deterministic and boring. 1 = creative and unpredictable.

**Demo:** Send the same prompt three times at temperatures 0, 0.7, and 1.0. *"Write me a 1-line tagline for a coffee shop."* Show the variation.

---

### 4. System prompt vs user prompt — 5 min
**Plain English:** Two channels — system sets the personality and rules, user is the actual question.

**Demo:** In the Claude workbench, send the same user message — *"Write me a 1-line bio"* — with two different system prompts: *"You are a pirate"* vs *"You are a corporate lawyer."* Read both responses out loud.

---

### 5. Context window — 5 min
**Plain English:** The total amount of text the model can consider at once. Working memory.

**Demo:** Paste a 200-page PDF or 50k-line log into Claude. Either it summarizes the whole thing, or it hits the limit. Show the limit.

---

### 6. RAG (Retrieval-Augmented Generation) — 5 min
**Plain English:** Look something up first, then ask the LLM. Standard way to give it knowledge it doesn't have.

**Demo:** Ask Claude a question about *your* notes — *"What did I commit to do for the next Build with AI meetup?"* Watch it guess or refuse. Then grep your notes for "meetup," paste the matches into the prompt, ask again. Completely different answer.

---

### 7. Tool use (function calling) — 5 min
**Plain English:** When the model calls *your* code to do something it can't — math, search, send an email.

**Demo:** Open Claude Code (which has bash built-in). Ask: *"What's 8,347 × 1,923?"* Watch it run a calculation instead of guessing. Or use a tool-use example in the API workbench.

---

### 8. MCP (Model Context Protocol) — 5 min
**Plain English:** A *standard* for tool use (#7). Same capability, but instead of every app wiring its own tools, an MCP server publishes a set of capabilities once and works with every MCP-compatible client — Claude Desktop, Claude Code, Cursor, ChatGPT. USB for AI.

**Demo:** In Claude Desktop or Claude Code with an MCP server connected (filesystem or GitHub), ask: *"What's the most recent file in my Downloads folder?"* or *"What PRs are open on this repo?"* Watch it use the tool — no custom wiring written tonight.

---

### 9. Agent — 5 min
**Plain English:** A model in a loop — calls a tool, reads the result, decides the next step, repeats until done.

**Demo:** Give Claude Code a small task: *"Find the largest file in this folder, gzip it, and tell me the new size."* Watch it run `ls`, pick the file, run `gzip`, run `ls` again, report back. Three or four tool calls, no human in the loop.

---

### 10. Hallucination — 5 min
**Plain English:** When the model makes something up confidently. The defining failure mode.

**Demo:** Ask for a peer-reviewed citation on something obscure: *"Give me a paper on moonlight's effect on bee navigation, with author and year."* Watch it invent one. Google the title — it doesn't exist.

---

## Closing — 3 min

> "You came in tonight thinking these were 10 separate things. They're actually a stack: LLMs predict the next token, temperature and system prompts shape what comes out, context window is the limit, RAG and tool use and MCP are how we work around that limit, agents put it all in a loop, and hallucination is the failure mode you have to design around. That's the whole field, in 10 words."

> "We do this monthly at the Build using AI meetup in DFW. Next session we put this vocabulary to work — live free-coding, idea to MVP from scratch. RSVP at meetup.com/build-using-ai."
