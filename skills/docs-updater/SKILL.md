---
name: docs-updater
description: Update project documentation when a task adds, changes, or removes code. Use this skill even when the request does not mention documentation.
---

# Docs Updater

Compare every code change with the related guides, examples, command help, API documentation, and comments. Update only inaccurate or incomplete text in the same change. Include any missing description of new public behavior.

- Use the existing documentation structure. Create a documentation file or folder only if the user asks for one.
- Use `README.md` to explain what the project does and how to install, configure, and use it. Keep implementation details out of this file.
- In an implementation comment, explain why the code needs a particular approach. Describe the steps only when complex logic is difficult to follow. In API documentation, describe the behavior that callers can expect.
- Write English documentation in ASD-STE100 Simplified Technical English. For other languages, apply its general rules in the language of the document. For word choice and examples, see the [writing rules](references/writing.md).
- Follow the official documentation rules for the component's language, framework, and tools. Use the format the project specifies. [Look up a convention](references/stack-conventions.md) only if you are unsure which rule applies.
