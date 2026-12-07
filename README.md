# Master Resume Updater

A Codex skill for turning project notes, reviews, and other evidence into a master resume you can draw from when applying for jobs. It updates the relevant role or project, merges achievements you’ve already recorded, and keeps the detail that a shorter application resume might leave out.

## Install from the Codex CLI

This repository publishes the plugin through its own Codex marketplace, `eni-resume-skills`. With a Codex CLI that supports `codex plugin`, run these commands from any directory.

```sh
codex plugin marketplace add eni-akin/master-resume-updater
codex plugin add master-resume-updater@eni-resume-skills
```

Check the installation before starting a new chat.

```sh
codex plugin list --marketplace eni-resume-skills
```

Look for `master-resume-updater@eni-resume-skills` with the status `installed, enabled`.

### Before your first save

- **For resume.lol**, provide the separate `resume` authoring skill with Jake’s Resume template and authenticate the `resumes-lol` MCP connection in Codex.
- **For a Google Drive copy**, connect Google Drive with edit access to the master document.

The [skill instructions](plugins/master-resume-updater/skills/master-resume-updater/SKILL.md) list the optional writing and formatting helpers.

## Try an update

In a new Codex chat, name your master resume and describe something you did. For example, someone who built an internal dashboard could write:

> $master-resume-updater Update my “Engineering Master” resume. During my internship I built a dashboard that showed failed nightly imports. The support team used it to decide which imports to rerun.

That evidence supports a bullet such as “Built a dashboard that surfaced failed nightly imports so the support team could identify which imports to rerun.” A claim about hours saved would need more evidence. For a substantial role or project, the skill aims for seven or more distinct achievements and asks for specific missing details when the record is thin.

## Where the update goes

| Destination | What to expect |
| --- | --- |
| resume.lol | The editable master is saved in Jake’s template. The skill reads it back and checks the rendered resume. |
| Google Drive | A supplied or linked master Google Doc is updated in place. A review supplied as evidence stays a source document. If you have no Drive master, the skill can offer to create one. |
| Local file | You choose the location and format before the skill writes a copy. |

After the update, look for the changed entries, their supporting evidence, any open questions, and a save status for each destination. If Drive is unavailable after resume.lol saves successfully, the report identifies the Drive copy as pending.
