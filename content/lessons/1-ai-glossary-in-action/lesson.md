# Free Intro — "AI Glossary in Action"

> 10 essential AI terms. Each one defined in plain English, then shown live. No slide walls — by the end, attendees can read any AI post or thread without bouncing on vocabulary.

**Format:** In-person or online (in-person is better for kickoff meetups)
**Duration:** ~60 min (5 open + 40 demos + 10 Q&A + 5 wrap)
**Audience:** Mixed-skill — beginners welcome, technical folks still get value
**Cost:** Free
**Outcome:** Attendees leave with working vocabulary AND a memory of seeing each term in action. They can read AI articles, RFPs, and posts without getting lost.

> Not a sales session. Education-first, community-flavored. If they ask about the Academy, tell them — but don't lead with it.

---

## Opening — 2 min

Don't start by defining "AI." Start with the problem:

> "If you've tried reading anything about AI in the last year, you've hit a wall of vocabulary — tokens, RAG, MCP, context windows, agents. Tonight we're going to walk through the 10 most common terms, and instead of just defining them, I'll show you each one live. By the end you'll be able to read any AI post without getting lost."

Then go straight to term 1.

---

## The 10 terms — 40 min (~4 min each)

The arc: **the model and its dials (LLM, token, temperature, system prompt) → extending it (context window, RAG) → giving it hands (tool use, MCP, agent) → the caveat (hallucination).**

### Title cards (visual anchors, not a slide deck)

Use **12 minimal title cards** as section dividers — *not* a slide deck. Demos are the point; cards are punctuation.

- **1 cover card** — the v3 event cover (already exists)
- **10 term cards** — each one is *only* `NN — Term Name: one-line plain-English definition` (pull from the "Plain English" line of each term below)
- **1 closing card** — Slack link + Meetup link + "thanks for coming"

Rhythm: title card on screen 5–15 seconds → switch to live demo → next title card. Cards orient late joiners, give people a screenshot anchor, and reset attention between demos. Holds in any format (in-person or online); critical online.

**Banned on cards:** bullet lists, screenshots of definitions, copy-paste of the lesson body, walls of text. The lesson body lives in the demo.

### 1. LLM (Large Language Model)
**Plain English:** A model that predicts the next token, one at a time, until it stops.

**Demo:** Open claude.ai. Type half a sentence: *"The capital of France is"*. Watch it complete. Then *"Write a haiku about Tuesday."* Same machinery, different output.

**Why this lands:** Demystifies the magic. It's all next-token prediction underneath.

---

### 2. Token / tokenization
**Plain English:** The unit of text the model reads — usually a chunk of a word, not a whole word.

**Demo:** Open a tokenizer. Paste 4 strings in this order:
- `"Hello, world."`
- `"tokenization"` (the word itself splits into ~3-4 tokens)
- `1234` vs `1,234` (one token vs three)
- A short sentence in Spanish or Japanese (2-3× more tokens than English)

**Why this lands:** Tokens are the unit of cost. Once people see "Spanish costs more," they understand pricing forever.

**Reference (numbers to drop on stage):** Erman Taylan's [LinkedIn post](https://www.linkedin.com/posts/etaylan_ai%C4%B1nt%C3%BCrk%C3%A7e-yerine-i%CC%87ngilizce-yazd%C4%B1%C4%9F%C4%B1n%C4%B1zda-activity-7455593587867619336-WgIM/) measured **Claude using ~2.07× more tokens for Turkish than English** (ChatGPT ~1.36×). Cause cited: Turkish is agglutinative; tokenizers are optimized for English. Same dynamic for Spanish, Japanese, Arabic — every non-English speaker is paying a hidden tokenizer tax.

![Tokenization overhead by language — OpenAI vs Anthropic](assets/images/tokenization-overhead-by-language.jpeg)
*Anchor slide for the "Spanish costs more" moment — pull this up the instant the demo prints `tokenización divertida`'s token count.*

![Tokenization overhead by provider × language](assets/images/tokenization-overhead-by-provider.jpeg)
*Backup deep-dive: every major provider × 10 languages. Drop in if someone asks "is this just an Anthropic thing?" — answer: no, but Claude's tokenizer is the most aggressive on agglutinative languages (Turkish 2.07×, Korean 2.59×, Arabic 2.74×, Hindi 3.11×).*

---

### 3. Temperature
**Plain English:** Randomness dial. 0 = deterministic and boring. 1 = creative and unpredictable.

**Demo:** Send the same prompt three times at temperatures 0, 0.7, and 1.0. *"Write me a 1-line tagline for a coffee shop."* Show the variation.

**Why this lands:** Visual, instant, and explains why "AI gives different answers each time."

---

### 4. System prompt vs user prompt
**Plain English:** Two channels — system sets the personality and rules, user is the actual question.

**Demo:** In the Claude workbench, send the same user message — *"Write me a 1-line bio"* — with two different system prompts: *"You are a pirate"* vs *"You are a corporate lawyer."* Read both responses out loud.

**Why this lands:** Explains the hidden layer behind every chatbot. ChatGPT's whole personality is its system prompt.

---

### 5. Context window
**Plain English:** The total amount of text the model can consider at once. Working memory.

**Demo:** Paste a 200-page PDF or 50k-line log into Claude. Either it summarizes the whole thing, or it hits the limit. Show the limit.

**Why this lands:** Explains why "Claude forgot what we said earlier" happens. It's not stupid — it ran out of room.

---

### 6. RAG (Retrieval-Augmented Generation)
**Plain English:** Look something up first, then ask the LLM. Standard way to give it knowledge it doesn't have.

**Demo:** Ask Claude a question about *your* notes — *"What did I commit to do for the next Build with AI meetup?"* Watch it guess or refuse. Then grep your notes for "meetup," paste the matches into the prompt, ask again. Completely different answer.

**Why this lands:** The before/after is dramatic. People immediately get why every AI product is "RAG over your docs."

---

### 7. Tool use (function calling)
**Plain English:** When the model calls *your* code to do something it can't — math, search, send an email.

**Demo:** Open Claude Code (which has bash built-in). Ask: *"What's 8,347 × 1,923?"* Watch it run a calculation instead of guessing. Or use a tool-use example in the API workbench.

**Why this lands:** This is the moment people realize AI isn't a chatbot — it's a brain that can use tools.

---

### 8. MCP (Model Context Protocol)
**Plain English:** A *standard* for tool use (#7). Same capability, but instead of every app wiring its own tools, an MCP server publishes a set of capabilities once and works with every MCP-compatible client — Claude Desktop, Claude Code, Cursor, ChatGPT. USB for AI.

> Connect this back to #7 explicitly: *"Tool use is the capability — the model can call code. MCP is how we make that portable so a tool you build works everywhere, not just in one app."*

> If someone asks what an MCP server actually exposes, three things: **tools** (actions the model can take), **resources** (reference material it can read — schemas, file lists, docs), and **prompts** (reusable workflow templates). Don't slow the demo for this — only mention if asked.

**Demo:** In Claude Desktop or Claude Code with an MCP server connected (filesystem or GitHub), ask: *"What's the most recent file in my Downloads folder?"* or *"What PRs are open on this repo?"* Watch it use the tool — no custom wiring written tonight.

**Why this lands:** Once people see MCP work, they get why it's the buzzword of 2026 — and why "agentic" tools are suddenly everywhere.

---

### 9. Agent
**Plain English:** A model in a loop — calls a tool, reads the result, decides the next step, repeats until done.

**Demo:** Give Claude Code a small task: *"Find the largest file in this folder, gzip it, and tell me the new size."* Watch it run `ls`, pick the file, run `gzip`, run `ls` again, report back. Three or four tool calls, no human in the loop.

**Why this lands:** The shift from chatbot → coworker happens in this demo.

---

### 10. Hallucination
**Plain English:** When the model makes something up confidently. The defining failure mode.

**Demo:** Ask for a peer-reviewed citation on something obscure: *"Give me a paper on moonlight's effect on bee navigation, with author and year."* Watch it invent one. Google the title — it doesn't exist.

**Why this lands:** Honest closer. Acknowledging the failure mode openly builds trust in the rest of the night. Also the natural bridge to *"this is why tool use and RAG matter — they ground the answer."*

---

## Open discussion — 10 min

Common questions:

- *"How do I know when it's hallucinating?"* → You don't, always. That's why tool use and RAG matter — they ground answers in real data. For anything important, verify.
- *"Which model should I use?"* → Claude for code and reasoning, ChatGPT for everyday chat, Gemini for Google integration. Pick one and get good at it before spreading.
- *"Is MCP only for Claude?"* → No. Open protocol — OpenAI and others are adopting it.
- *"Where do I actually start?"* → claude.ai, free tier. Pick one term from tonight you want to try, try it tomorrow.
- *"How do I get better at this?"* → Show up to the next meetup. (Mention the Academy only if asked directly.)

---

## Wrap — 3 min

> "You came in tonight thinking these were 10 separate things. They're actually a stack: LLMs predict the next token, temperature and system prompts shape what comes out, context window is the limit, RAG and tool use and MCP are how we work around that limit, agents put it all in a loop, and hallucination is the failure mode you have to design around. That's the whole field, in 10 words."

If a Slack/community exists:

> "We do this monthly at the Build with AI meetup in DFW. Next session goes deeper on one of these. RSVP at meetup.com/build-using-ai or join Slack at build-using-ai.slack.com."

---

## What to have ready

- [ ] Tokenizer open in a browser tab (platform.openai.com/tokenizer or Anthropic's)
- [ ] claude.ai open, logged in
- [ ] Claude workbench (console.anthropic.com) for system-prompt + temperature demos
- [ ] Claude Code or Claude Desktop with at least one MCP server connected (filesystem is the simplest)
- [ ] A real notes file or repo for the RAG demo
- [ ] A large file (200+ pages) ready for the context-window demo
- [ ] Slack invite + Meetup link ready for the end
- [ ] **12 title cards** ready (cover + 10 term cards + closing) — see "Title cards" section above. NOT a slide deck.
