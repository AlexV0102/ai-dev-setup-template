# Audit: is this repo ready for a coding agent?

Twenty questions to ask before a team works with an agent in a repository, and again a month later. Each one names the problem it catches. Answer with what the repo shows, not with what the team intends: open the files and run the commands.

A "no" is not a failure; it is the next thing to fix. Fix in this order, cheapest that holds first: a test, then a hook or script, then a checklist item, and only then a line in `CLAUDE.md`. _Why: a rule in prose depends on the agent's attention; a script does not._

## Instructions

1. **Is there one source of truth for agent rules?** `AGENTS.md` (or `CLAUDE.md`) holds the rules; other tool files import it rather than copy it. _Problem it catches: two copies drift, and each agent follows a different one._
2. **Can a new person read the instructions in five minutes?** Under roughly 200 lines, with detail moved to path-scoped rules and on-demand skills. _Problem: long instructions dilute the few that matter._
3. **Does every rule have a reason?** One line of _why_ next to each rule. _Problem: a rule without a reason gets deleted, or followed where it does not apply._
4. **Are the commands exact?** Install, dev, the gate, one single test, E2E: copy-pasteable, and they work today. _Problem: the agent guesses a command, it fails, and it "fixes" the wrong thing._
5. **Does `CLAUDE.md` say what the agent repeatedly gets wrong here?** A short "Project specifics" section, not a generic style guide. _Problem: the same mistake is corrected by hand in every session._

## The loop

6. **Does work start from a written task with acceptance criteria?** In a tracker or in the repo. _Problem: the agent builds what the code suggests, not what was asked._
7. **Is large work split into stages that each end in a working commit?** _Problem: one huge diff nobody can review or revert._
8. **Does "done" require evidence?** Commands, counts, the commit, and an explicit NOT RUN list. _Problem: "tests pass" that nobody can check later._

## The gate

9. **Is there one command that runs hygiene, format, typecheck, tests and build, cheapest first?** _Problem: the agent runs only the part that passes._
10. **Does CI run the same command?** _Problem: green on the laptop, red or unchecked on the branch._
11. **Is something stopping secrets and build output from being committed?** A hygiene script in the gate, not only `.gitignore`. _Problem: a `.env` file in history is a rotation, not a revert._
12. **Do browser tests exist for the main journeys, and does someone run them before a merge?** _Problem: "it built" is reported as "it works"._

## Reviews

13. **Does a reviewer get the task and the diff, rather than the author's summary?** _Problem: the review checks the story the author told, not the code._
14. **Is there a cap on review rounds?** For example three, then a person decides. _Problem: an agent and a reviewer agent loop forever on taste._
15. **Do security-sensitive changes get a separate review?** Auth, ownership checks, input validation, uploads, secrets, AI tools. _Problem: a general review misses the sibling route without the check._
16. **Does a person read the whole diff before merge?** _Problem: approval by summary._

## Guardrails

17. **Are dangerous or blocking commands handled by hooks?** Foreground dev servers, watchers, `git push --force`, reading `.env`. _Problem: a hung session or a leaked secret._
18. **Are the agent's permissions written down and committed?** `.claude/settings.json`, with personal overrides in an ignored local file. _Problem: every developer runs a different, unknown setup._
19. **Is there a scratch folder that Git ignores?** _Problem: logs and one-off scripts land in commits._

## Team

20. **Does the setup change when the team finds a new failure?** A short note per incident (problem, cause, fix) and the fix moved up the ladder: test, hook, checklist, rule. _Problem: the same incident, every month._

## Reading the result

- **0 to 4 "no"**: the setup works; keep the incident notes going.
- **5 to 10 "no"**: start with the gate (9 to 11) and the review questions (13 and 16); they catch the most for the least effort.
- **More than 10**: copy this template's [`AGENTS.md`](../AGENTS.md), [`.claude/`](../.claude) and [`scripts/check-repo-hygiene.mjs`](../scripts/check-repo-hygiene.mjs), fill the placeholders, then audit again.
