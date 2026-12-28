# Part 2: set up the work device

Open Claude Code on the work device, in the folder that holds this repo, and paste this:

```
Read README.md, claude/CLAUDE.md and PART-2.md in this folder. Then do Part 2 with me, following "Steps for Claude" in PART-2.md. Look things up yourself first, and ask me only what you can't find out.
```

## Steps for Claude

1. **Look, change nothing.** The main folder for all projects is `Claude-dev`, in Joey's user folder. Check what's in it, and whether any repos live elsewhere (don't move them without asking). Check the operating system, the Claude Code version, what is already in `~/.claude`, which settings the company manages, and which connectors and tools are already available.
2. **Ask Joey,** at most 5 questions at a time, each with a recommended answer:
   - Which repos and languages does the job use, and how do they get tested and deployed?
   - Where do tickets, docs, chat and code reviews live? Those are the candidate connectors.
   - What does the company allow: connectors, plugins, outside code, and what data Claude may see?
   - What are the team's branch, commit and PR rules? Is AI attribution in commits wanted?
   - Which jobs repeat every week? Those are the candidate skills.
3. **Show one plan** for all of it and wait for approval:
   - **Rules:** copy `claude/CLAUDE.md` and `claude/agents/reviewer.md` into `~/.claude`. If a file is already there, back it up and show how the two would merge. Never overwrite it.
   - **Toolbox:** copy `templates/toolbox.md` to `Claude-dev/toolbox.md` and list what's really in use.
   - **Connectors:** only approved ones that a real weekly job needs. Start each one read-only where possible. Joey signs in to each one personally.
   - **Permissions:** allow the safe commands used every day, such as read-only Git and the test command, so prompts stay rare. Keep everything under "Ask first" asking.
   - **Playbooks:** one per active project, from `templates/playbook.md`, starting with the main repo. If the team doesn't want a `CLAUDE.md` in a shared repo, use `CLAUDE.local.md` and keep it out of Git. Consider a Stop hook that runs the fast tests when code changed.
4. **Clear the stale docs.** In Joey's own projects, list docs that are outdated, duplicated or contradicted by the code, and say for each one: fix, delete or mark stale. Act on the list once Joey approves it.
5. **Prove it.** In a fresh chat, ask Claude how Joey works and what it must ask first. Then do one small real task from start to finish.

Work details stay on the work device. Never commit or push them to this repo: no company names, code, links, ticket text or connector settings.
