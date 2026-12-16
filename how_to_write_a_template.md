# How to Write a Template

**Purpose:** Turn a recurring document need into a reusable Markdown template that someone else can fill correctly without asking the author what each section means.

**Use this procedure** to create or revise a blank template. To fill an existing template, follow [Start here](./templates.md#start-here) instead. [`templates.md`](./templates.md) remains the single master catalogue; this file explains the authoring workflow and does not create another master.

## 1. Decide whether a new template is needed

1. Name the repeated output, its audience, and the decision or action it supports. Write the objective as an observable result: “An on-call lead can hand over an open issue with one clear next action.”
2. Check the [template index](./templates.md#template-index) for the same purpose. **Reuse** a match that already works. **Revise** it if the purpose is unchanged but required information or instructions are missing. **Create** a new template only when the output or audience is materially different.
3. Identify the authoritative destination for completed copies, who maintains the template, and any owner approval required for changes. A template does not authorize actions or changes to its source records.

## 2. Establish the section order

Use the catalogue's [Template definition](./templates.md#template-definition) as the starter. Keep authoring instructions outside the copyable body.

| Catalogue section, in order | What to write |
| --- | --- |
| Name and identity | Use a descriptive name, a unique lowercase kebab-case ID, a version, and a status. State the purpose, when to use it, and any important exclusions. |
| Required inputs | List the information the author needs, where to verify it, and which inputs are optional. Name the action to take if a required input is missing. |
| Human and AI instructions | Explain how to fill the body, which headings are fixed, what may repeat or be omitted, and what must not be changed. |
| Template body | Provide only the headings, labels, placeholders, and structure that belong in a completed copy. Use the catalogue's exact body-boundary markers. |
| Completion checks | List observable checks for a usable output. Include what would prevent it from being marked complete. |
| Compatibility notes, if needed | Name any renderer-dependent feature and give a plain Markdown fallback. |

Start the **copyable document** with a title and an **Objective** section, unless the governing project already has an approved order. Next put the context or inputs the reader needs, then the main work or decisions, then the checks and references. Use the same fixed headings and order in the template and its completed example. If a section is optional, say when to omit it or when to mark it “Not applicable.” Do not silently add or reorder required sections in an example.

## 3. Write fields people can fill

- Use descriptive placeholders such as `{{next_action}}` rather than `{{text}}`. Identify the expected type or format when it matters, such as a date with its timezone or a link to verification evidence.
- Use one prompt per field and say what a good answer contains. “Name the person accountable for the next action” is more useful than “Enter owner details.”
- Define the difference between **missing** and **not applicable**. A missing required value stays explicitly missing and blocks completion. An optional field can follow the documented omission rule. Never invent a value to clear a placeholder.
- Use numbered lists for sequential work, bullets for related facts, and tables when each row has the same fields. Keep examples clearly fictional and outside the copyable body. Preserve quoted source text and links in completed copies.

## 4. Test a first-time use

Copy only the marked body into a separate scratch document and fill it with fictional inputs. Confirm the result has the intended heading order, no unresolved required placeholders, working links, and enough detail for a reader to act. Then omit one required input and repeat: the instructions should identify the missing field and prevent a false “done.” Make sure an optional field can be omitted without producing a broken sentence or heading.

**Fictional example: incident handoff.** The body has **Objective**, **Current state**, **Next action**, and **Completion check**, in that order. “Refresh the demo cache; owner: Sample Operator” supplies a specific action and owner. If `{{action_owner}}` is missing, record “Missing: action owner” and leave the handoff incomplete. An optional reference link can be omitted if there is none. Neither test changes the catalogue.

## 5. Save, link, and verify

- When a template change is authorized, edit the intended catalogue entry and its index row together. Keep the filename and stable template ID; update the template and catalogue versions for a substantive revision. Leave completed copies and unrelated entries alone.
- Before publishing, verify that the body markers are unique, the index link resolves, and the blank structure contains no private records, identifiers, private links, or credentials. Use the [catalogue publication rules](./templates.md#approval-revisions-and-publication).
- Finish only when the approved version is on the authorized GitHub branch, the remote file and links match what was reviewed, and the commit receipt identifies the exact revision.

[Back to the repository README](./README.md)
