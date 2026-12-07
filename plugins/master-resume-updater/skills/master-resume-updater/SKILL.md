---
name: master-resume-updater
description: Update a comprehensive master resume from new evidence and reconcile its resume.lol and Google Drive copies. Use when the user asks to maintain their career record across roles and projects.
---

# Update the master resume

## Identify the master and its evidence

Use the resume the user names or supplies. Resolve its editable counterpart on resume.lol using the required `resume` skill below. If several records could be the master, ask which one to update. If none exists, offer to create one from the supplied material.

Read the current master and the evidence the user identifies, including conversation details, rough notes, project repositories, reviews and linked documents. Distinguish a Drive **master** from a Drive **source** such as a performance review. Only the master is a save destination. Read both copies before drafting when available. Carry forward unique achievements from either copy. Ask which fact is correct when dates, titles, ownership, metrics or other claims conflict. Leave the disputed detail pending until resolved.

## Update the record

Review the whole master for missing or weak bullets. Edit the entries affected by the evidence and preserve unrelated experience. Merge repeated achievements into their existing entries. Add skills, projects, credentials and role changes where the source supports them. Keep the master comprehensive across pages. Job-specific selection belongs to a later tailoring request.

Aim for **seven or more distinct, supported achievement bullets per substantial role or project**. Describe the person's contribution, how they did it and the outcome where known. A repository may establish what a feature does while leaving individual ownership or impact unclear. Ask for those facts before claiming them. Keep useful qualitative bullets when no metric is available. If an entry falls short, record its supported count and ask a targeted question about missing work or outcomes. Save independently supported changes while questions are open.

## Use the named helpers

Resolve helpers by name in the current skill catalog. For the required authoring workflow, follow the workspace's designated `skills/resume/SKILL.md` when present, otherwise resolve the installed `resume` skill. The verified local path hints below are relative to `~/.codex/skills/`.

| Helper | Installed path hint | When to use |
| --- | --- | --- |
| resume | resume/SKILL.md | Every saved edit, for resumes-lol MCP and Jake's official template |
| resume-bullet-writer | resume-bullet-writer/SKILL.md | Turn evidence into distinct achievement bullets |
| resume-quantifier | resume-quantifier/SKILL.md | Identify a measurable result and confirm the number from evidence |
| resume-formatter | resume-formatter/SKILL.md | Improve readability within Jake's layout |
| resume-version-manager | resume-version-manager/SKILL.md | Identify the master among variants or reconcile copies |

Source repositories for these installed helpers are unverified. Record a verified repository URL and skill subdirectory alongside its entry when supplied or established from installation metadata. If a needed helper is missing, explain its purpose and offer installation from a verified source. Ask for the source if unknown and install only with the user's agreement. Continue without a declined optional helper. If required authoring support is unavailable, report the blocker and leave saves pending.

## Save and verify

1. Save supported changes to resume.lol using Jake's Resume template and the required skill's revision guard, readback and rendered HTML check. Use the verified result for secondary copies. If all evidence is already reflected, skip redundant writes.
2. Update a supplied or already linked Drive master **in place**, without asking again. Otherwise, if Drive is available, offer to create a copy and wait for the user's choice. For a native Google Doc, follow the Google Docs skill, preserve the document ID, apply Jake's layout and guard the write with the revision read. Verify content and formatting after saving. If the supplied file type cannot be updated in place, report the limitation before proposing another destination.
3. On a failed Drive save, check the latest state before retrying. Reconcile concurrent edits, then retry once when safe. If a new document may already have been created, resolve its identity before retrying creation. If Drive remains unavailable or a conflict needs input, retain the verified resume.lol update and mark Drive pending. If the Drive original could not be read, identify reconciliation as pending too.
4. For a local copy, agree on the location and format with the user before writing. Verify the resulting file at the agreed path.

Return the master identifier or edit link, a concise account of changed entries and their evidence, remaining bullet gaps and questions, and the verified or pending status of each destination. If nothing changed, say which evidence was already covered.
