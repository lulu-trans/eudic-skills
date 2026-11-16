<p align="center"><a href="README.md">简体中文</a> · English</p>

<p align="center">
  <img src="docs/images/eudic-icon.svg" width="60" height="60" alt="Eudic icon" />
</p>

<h1 align="center">Eudic Vocabulary & Notes Skills</h1>

<p align="center"><strong>Capture new words and notes. Keep the sentences and context that make them meaningful.</strong></p>

Use your favorite AI assistant to organize the words, original sentences, and personal insights you encounter while reading and learning in Eudic. Save words, keep notes, revisit reading context, and organize vocabulary lists by topic to review words in context.

This repository provides `eudic-openapi-skills`, which connects your AI assistant to your personal learning data in Eudic.

<p align="center">
  <a href="#features">📚 Features</a> ·
  <a href="#quick-start">🚀 Quick start</a> ·
  <a href="#everyday-workflows">💡 Everyday workflows</a> ·
  <a href="https://my.eudic.net/OpenAPI/Doc_Skills">📖 Official guide (Chinese)</a>
</p>

## Features

| Learning material | What you can do |
| --- | --- |
| 📚 Vocabulary lists | Browse saved words, add multiple words at once, and create or rename lists by learning topic |
| 📝 Word notes | Look up personal notes and record meanings, usage, and learning insights |
| 🔎 Reading records | Filter existing records by date and whether words have been saved to a vocabulary list; retrieve saved definitions and original context |
| 💬 Saved example sentences | Review saved sentences, translations, and comments to study words in context |

Turn reading into a vocabulary collection: **Paste an article → Review suggested words and their original sentences → Choose what to save → Add them to a vocabulary list**.

## Quick start

### 1. 📦 Install the skill

Send this prompt to an AI assistant that supports skill installation:

```text
Install eudic-openapi-skills from this GitHub repository: https://github.com/lulu-trans/eudic-skills
```

You can also install it with the Skills CLI (requires Node.js and `npx`):

```bash
npx skills add lulu-trans/eudic-skills --skill eudic-openapi-skills
```

Follow the prompts to choose your client. Installation defaults to the current project; append `-g` for a user-wide installation. See the [official Skills CLI documentation](https://github.com/vercel-labs/skills).

### 2. 🔑 Set up Eudic authorization

Sign in to the [Eudic authorization page](https://my.eudic.net/OpenAPI/Authorization) and copy the complete authorization value, including its `NIS ` prefix.

![Eudic authorization page: select 获取授权 on the left, then copy the complete value including the NIS prefix on the right](docs/images/skill-authorization.png)

In a private conversation with your AI assistant, provide the complete value you copied and ask it to help with configuration:

```text
Here is my Eudic authorization value. Help me configure eudic-openapi-skills to manage my vocabulary lists, notes, and reading records. Do not display the authorization value in your replies or write it to project files.

Authorization: paste the complete value copied from the webpage here
```

### 3. ✅ Query your vocabulary lists

Once configuration is complete, send:

```text
Use eudic-openapi-skills to list my English vocabulary lists in Eudic. Only read data; do not make changes or output my authorization value.
```

When your lists appear, you can refer to them by name, for example: “Show the first 20 words in ‘Reading Vocabulary’.”

## Everyday workflows

After installation and authorization, send any of the prompts below to your assistant. If it does not use the skill automatically, start with “Use eudic-openapi-skills”. Replace the list names, words, and date ranges with your own.

### 📖 Collect vocabulary from an article

Paste a reading passage and ask your assistant to suggest useful words with their original sentences. Choose which ones to save.

> Read the English article below and pick 10 words worth learning. Explain what each word means in the article and keep its original sentence. Show me the candidates first. After I confirm, add the selected words with their original sentences to my English vocabulary list “Reading Vocabulary”.
>
> Article: paste the text here.

After reviewing the candidates, you can say: “Save only words 2, 4, and 6, keeping their original sentences.” The first step only prepares suggestions; words are saved after your confirmation, and the assistant reports the result.

### 🔎 Revisit recent reading records

Filter your personal reading records by date and whether words have been saved to a vocabulary list.

> Show my English reading records from the last 7 days, limited to entries not yet saved to a vocabulary list. Return the first 20 entries and keep their existing definitions and original context.

Follow up with “Show the next page” or “Format those results as Markdown so I can copy them”.

### 📝 Keep and organize word notes

Save your own understanding, or retrieve an existing note before adding to it.

> Look up my English note for hello. Show the original note without changing it.

> Save the English note “Commonly used as a greeting” for hello. If a note already exists, show me the old content first and wait for me to decide whether to overwrite it.

Saving a note does not automatically add the word to a vocabulary list. If you also want to save the word, include that in your request.

### 🗂️ Organize vocabulary lists by topic

Group words by learning topic so they are easier to find and review.

> Create an English vocabulary list called “Travel English” in Eudic. If a list with that name already exists, tell me instead of creating a duplicate.

> Add itinerary, layover, and boarding to my English vocabulary list “Travel English”. If that list does not exist, show my existing lists so I can choose one.

To rename it, follow up with: “Rename my English vocabulary list ‘Travel English’ to ‘Travel & Everyday Life’, keeping all its words.”

### 💬 Review words in context

Review words alongside their original sentences and your personal records, or browse saved example sentences on their own.

> Show the first 20 words in my English vocabulary list “Reading Vocabulary”, organized by word, definition, and saved context.

> List my saved English example sentences. Return the first 20, keeping their existing translations and comments.

Results reflect your saved personal records. The assistant will identify missing context or notes and distinguish newly generated explanations from your original records.

## About the skill

| Skill | Purpose | Details |
| --- | --- | --- |
| `eudic-openapi-skills` | Manage your personal Eudic vocabulary lists, reading records, notes, and example sentences | [View skill instructions](skills/eudic-openapi-skills/SKILL.md) |
