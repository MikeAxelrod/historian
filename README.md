# historian
An historian agent skill.

This is a portable Agent Skills package for historical research, source tiering, and contradiction logging.

This is an early release and should be considered a work in progress. (Handle with care)

## Design goals abd caveats
1. Portability and flexibilty. This skill can be used either as a single file loaded into an AI client or as a full dirctory "kit" to get use started clollecting refernces and such.

2. The skill has a fall back rule so if the AI agent does not (or cannot) find the supporting subbdireectories it will simply function from the single SKILL.md file.

3. The scripts/ directory is optional, not mandatory. A Python validator in scripts/ is great if you run a local/Codex harness, but you can place a plain-text fallback checklist in references/ This might help if you run the skill inside a hosted chat flow.

4. Flatten or explicitly name anything in references/ and assets/. Deeply nested folders (references/sub/rubric.md) are the first thing to break during export/import; reference exact filenames from SKILL.md and keep templates in readable Markdown/JSON/CSV where possible.

5. Watch tool and governance boundaries. Skills instruct the model to use tools it already has, they don't grant extra filesystem, network, or connector permissions on their own. 