# HW5 Retrospective

## How did the custom skill change my workflow?

My skill, `clear-review`, is for reviewing my partner's pull requests and for checking before I push my own work. Before it, our review rules were already in CLAUDE.md, but how carefully I followed them depended on the day. Sometimes I forgot to run the tests against the latest main, or I wrote vague comments.

With the skill, every review follows the same steps. Claude reads the issue and the plan first, runs the checks on the PR merged with main, writes one point for each C.L.E.A.R. letter, and shows me the draft before posting anything. Reviews became easier and more consistent, and they caught real bugs. One was a mismatch where the server trimmed text but the client didn't. Pushing also got less stressful, because the skill tells me if my partner is changing the same files before I push.

The v1 to v2 iteration was the most useful part. Using v1 on real PRs showed gaps I didn't expect. The push check sometimes looked at the wrong branch. Two kinds of problems we found in reviews weren't on the checklist. And Claude once posted a short comment without asking me first. Each of these became a change in v2. I learned that a skill only gets good after you use it on real work.

## What did MCP integration enable that wasn't possible before?

Our app uses Neon, and every preview deployment on Vercel gets its own database branch. Before, Claude Code could read our migration files and PRs but couldn't see the databases. To check a preview database, I had to open the Neon console and run queries by hand.

After connecting the Neon MCP server, I could ask one question: is our newest migration applied on the PR #72 preview database, and are there any old preview branches to clean up? Claude checked the branches, compared the schemas, looked at the migration table, and matched it with the PR status from GitHub. That used to take several tools and a lot of copying. The cleanup check also matters for us, because Neon has a 10-branch limit and our previews broke once when we hit it.

I set the server to read-only and limited it to our one project, so I wasn't worried about it changing anything. Setup did have one problem. It kept saying "project not found" because I had two Neon accounts with the same email, one created through Vercel and one through GitHub. It took a while to figure out, but now it's written down in the setup doc.

## What would I build next?

First, I would turn the MCP demo into a skill, something like `/preview-db-check`, and run it before merging any PR that adds a migration. Second, I would let `clear-review` use the Neon server, so a review can check the real preview database instead of only reading the SQL file. I'd also like a small hook that warns us before we hit the 10-branch limit, and maybe a browser MCP server like Playwright to test the preview sites during review.
