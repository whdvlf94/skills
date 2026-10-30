---
name: secondbrain
description: "Capture useful parts of an ongoing LLM conversation in the user's local SecondBrain Markdown vault, routing company-owned material to Work and personally owned material to Personal, preserving concise raw evidence, and updating durable wiki knowledge. Use for $secondbrain, /secondbrain, `secondbrain:`, or explicit requests to save something in SecondBrain or Obsidian. For vague requests such as '정리해둬' or '기억해줘', confirm the storage intent; do not activate for ordinary summarization."
---

# SecondBrain Capture

Capture the parts of the current conversation that will remain useful without turning
the vault into a transcript archive.

## Vault and Invocation

The configured vault root is:

```text
/Users/jpyoon/Google Drive/내 드라이브/SecondBrain
```

Recognize these equivalent invocation forms:

- `$secondbrain [work|personal]`
- `/secondbrain [work|personal]`
- `secondbrain: <request>`
- An explicit request to record or save the current material in SecondBrain or Obsidian

An explicit invocation authorizes ordinary additive capture work: creating a raw note,
updating or creating relevant wiki pages, and updating the target index. If the vault
root does not exist, do not create a replacement elsewhere; ask the user for the new
location.

Do not treat an ordinary request to summarize as a storage request. For ambiguous
phrases such as "노트로 남겨줘", "정리해둬", or "기억해줘", confirm that the user
means this SecondBrain rather than the current chat or another memory system.

## Select One Vault Before Reading

Resolve the target before opening either vault:

- **Work:** material created, owned, or managed for a company or organization,
  including meetings, company projects, and company development work.
- **Personal:** material the user personally owns and manages, including daily life,
  learning, interests, and personal development projects.

Ownership determines the target, not the technical or non-technical subject matter.
A personal coding project belongs in Personal. If the target is unclear or missing,
ask one concise question. If the conversation mixes Work and Personal material, ask
whether to capture only one side or create two strictly separated captures. Never put
company material in a Personal raw note or personal material in a Work raw note.
Do not inspect both vaults to infer the answer.

After selecting the target:

1. Read the target `AGENTS.md` completely and follow it as the authority.
2. Read `context/CTX-now.md` and `index.md`.
3. Search only the relevant wiki, references, and raw material needed for this capture.
4. Exclude conversation content owned by the other vault.
5. Do not read or modify the other vault unless the user explicitly requests a
   separate capture for it. When both are requested, process each capture independently.

## Capture the Conversation

Preserve enough evidence to understand where the distilled knowledge came from, but do
not save the full transcript by default.

- If the conversation contains no concrete material to preserve, create nothing and ask
  what the user wants recorded.
- Normally create one concise source note at
  `raw/inbox/YYYY-MM-DD-<descriptive-slug>.md`, using the user's local date.
- Include the capture purpose, relevant context or excerpts, and the material selected
  for distillation. Paraphrase where a verbatim transcript adds no value.
- If several topics appeared in one conversation, keep one raw capture and split the
  durable knowledge into separate wiki pages by topic. This applies only within one
  ownership boundary; mixed Work and Personal content requires separate raw captures.
- Save the complete transcript only when the user explicitly requests it.
- If the content is explicitly a meeting record, follow the target `AGENTS.md` rules
  for meeting originals rather than forcing it into `raw/inbox/`.
- For a very short, self-contained fact where a raw note would add no useful evidence,
  update the relevant wiki directly and report that the raw capture was skipped.

Never record passwords, API keys, tokens, certificates, recovery codes, or other
secrets. Do not reproduce secret values in the completion report. Before finishing,
review the files written in this capture for accidental secret exposure. If the
conversation appears to contain a real exposed credential, advise the user to revoke
or rotate it without repeating its value. Apply the target vault's stricter privacy
and security rules. Do not modify, move, rename, or delete an existing raw file unless
the user explicitly requests it.

## Distill Durable Knowledge

Search for a relevant wiki page before creating one. Prefer updating an existing page.
When a new page is needed, keep one principal topic per page.

Distill only useful, supported material such as:

- Decisions and their rationale
- Reusable procedures or commands
- Architecture, system behavior, and operational constraints
- Lessons learned, pitfalls, and resolved misunderstandings
- Concrete follow-up actions when they remain relevant

Separate confirmed facts from interpretation or inference. Do not invent missing
details. Link related pages with Obsidian internal links and record the raw source at
the bottom of the wiki page according to the target rules.

For Work development material, put project-specific knowledge that is likely to be
reused into the wiki. Keep general background knowledge in the completion report unless
it directly explains or changes the project record.

After adding or updating a wiki page, update the target `index.md`. Ask before changing
`context/CTX-now.md`, current priorities, or similarly high-impact context unless the
user explicitly requested that change.

## Confirmation Boundaries

Proceed without another confirmation when the target and requested capture are clear.
Ask before:

- Choosing between Work and Personal when ownership is unclear
- Deleting, moving, or renaming existing material
- Replacing substantial existing content
- Changing current priorities or major context
- Recording sensitive or uncertain company or personal facts, such as customer or
  personnel data, legal matters, private financial details, or unverified allegations

Do not change `.obsidian/` settings as part of a capture.

## Completion Report

Keep the report concise and include:

1. The files created or updated
2. The captured core content
3. Any skipped or deferred operation that matters

Do not quote excluded secrets or sensitive material in this report.

For Work development captures, finish with a short learning-oriented section containing
up to three genuinely useful points the user may not know or that are valuable to know
together. Focus on concepts, design rationale, or pitfalls. Omit the section when there
is nothing meaningful to add, avoid generic filler, and label inference as inference.
