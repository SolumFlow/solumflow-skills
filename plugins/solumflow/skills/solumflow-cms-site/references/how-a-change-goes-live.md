# How a change goes live

**You prepare a change; a person puts it live.** That holds for the content and for the code, for a small repair as much as for a new page, and also when somebody in the conversation asks you to do it yourself: say what is ready and who puts it live, and stop there.

- **A release** (code and content together, reviewed by the client) goes live when the client approves it in SolumFlow.
- **A loose change to the code**, with no new content, is put live by the administrator, and by nobody else: in SolumFlow where production builds wait, and by merging the pull request on any other site.

So on a site that is live you never run `vercel --prod`, `vercel promote`, `vercel rollback` or `vercel alias`, never press the same thing in the hosting's dashboard or call its API for it, and never switch on the setting that gives a new production build the domain by itself ("Auto-assign Custom Production Domains" at Vercel). No tool of the SolumFlow MCP server puts a site live either; do not look for a way around that.

## First: does a merge go live by itself?

It decides how far you may go, so find it out before the first change and write the answer in the site's `AGENTS.md` (the block below).

- **Production builds wait.** SolumFlow has set up the site's dev environment (`dev.<the site's domain>`), **and the administrator confirmed that "Auto-assign Custom Production Domains" is off** in the Vercel project. The address alone proves nothing: it can be there while the setting is still on. A merge to `main` then makes a production build that waits, without the domain, until somebody puts it live in SolumFlow. You may merge to `main` once the project's own checks are green and no release is waiting there ("Direct", step 2).
- **A merge goes live at once.** Any other site: the host gives every build of `main` the domain. **There a merge to `main`, or a push to it, is putting the change live, so you do neither.** Push a branch, open a pull request, and leave the merge to the person who manages the site.

Not sure which of the two: ask the person who manages the site, and until they answer treat it as the second. A dev environment is set up by SolumFlow's administrator, not by you, and not at Vercel by hand.

A site that has never been online has nothing to protect yet. Its first deploy is still the owner's.

## Which route

Ask this first for every change, and say which one you take.

| Route | For | You prepare | Who puts it live |
| --- | --- | --- | --- |
| **With review** | anything a visitor sees, and every change with new content | the code on `dev`, the content in a release | the client, by approving the release in SolumFlow |
| **Direct** | a small or invisible change to the code, no content | the change on `main`, or a pull request where a merge goes live at once | the administrator |
| **Emergency** | something is broken on the live site | the repair on a branch from the commit that is live | the administrator |

### With review

Needs a website on SolumFlow's CMS, its dev environment, **production builds that wait** (the first of the two above), and the tools `cms_release_*` of the MCP server. Is one of them missing or not confirmed, say which, and do not start a release: step 5 would put unreviewed code live. The change then goes as a pull request that you leave open, and the content as ordinary drafts.

1. Work on a branch and give the release the name of that branch: `cms_release_open` with a title the client understands ("Nieuwe assortimentpagina"). A website has one unfinished release at a time.
2. Put `{ "branch": "<that name>" }` in `.solumflow/release.json` and commit it. It is the one file of the release that goes into git.
3. Save each page, item, menu or settings with `cms_release_save_document`. It sends the whole content, so read the release first (`cms_release_read`).
4. Has the client a draft of their own of the same page, read it with `cms_release_customer_draft`. Merge what fits into the release, leave the rest standing, and say which with `cms_release_mark_customer_draft`.
5. Is there a loose change on `main` that the administrator has not put live yet, wait until that is done: the client's approval would put it live too. Then merge `main` into `dev`, so the client reviews what goes live. Merge the branch into `dev`, and `dev` into `main`, all with a merge commit and never a squash: SolumFlow looks for the commit the client reviewed in the production build, and a squash loses it. The production build then waits.
6. `cms_release_ready_for_review` with the commit of `dev`. SolumFlow builds it on the dev environment and tells the client.
7. The client's remarks come back as tasks in the website's project. Open the release again for the same branch (`cms_release_open`), work them in, and go through steps 3 to 6 once more.
8. After the client approved it and the site is live: remove `.solumflow/release.json` from `dev` and `main`.

### Direct

1. Make the change on a branch from `main`, not from `dev` (`dev` may hold a release), and run the project's checks.
2. Before anything goes to `main`: does `main` hold the code of a release that is not live? That is any release that is not finished, whatever its status, also one the client sent back. **Then do not merge.** What waits on `main` goes live as a whole: the administrator would put the release live without the client's approval, and the client's approval would put your change live without anybody having looked at it. Take the change along in the release, or leave the pull request open until the release is live, and tell the administrator not to merge it before then. Was the last release rolled back, its code is still in `main`: that is reverted there first.
3. Production builds wait: merge it to `main`. A merge goes live at once: open the pull request and leave it.
4. Ask the administrator to put it live, or to merge the pull request, with the message below.

### Emergency

1. Is the site down or selling wrong, say first that the administrator can put the previous production build back. That needs no new code.
2. Branch from the commit that is live, not from `main`: `main` may hold a release nobody approved. The administrator can see in the hosting which commit that is.
3. Repair only what is broken, run the checks, push the branch, and ask the administrator to make a production build of it by hand in Vercel and put that one live in SolumFlow. SolumFlow does not make that build itself, and a pushed branch only gives a preview. Where a merge goes live at once, open a pull request to `main` and say that it is urgent.
4. Bring the repair into `main` and `dev` afterwards, so the next release holds it: without it, that release would put the fault back. This is the one change that may join a release already waiting on `main`; say so to the administrator. Where a merge goes live at once, it is a pull request again.

## Asking for it

Write it so that somebody who did not follow the work can decide. In the person's language, for example:

> De wijziging staat klaar, maar is nog niet live.
>
> Wat er verandert: het telefoonnummer onderaan elke pagina is aan te tikken op een telefoon.
> Waar het staat: commit `3f9c2ab` op `main`; de productiebuild wacht.
> Nagekeken: typecontrole, linter en build zijn groen, en ik heb de pagina lokaal bekeken.
>
> De beheerder kan haar in SolumFlow live zetten.

On a site where a merge goes live at once the last two lines are different:

> Waar het staat: pull request #14, nog niet gemerged.
>
> Mergen zet haar meteen live. Dat doet de beheerder van de site.

Never report a change as live because it is merged. It is live when the person who puts it live says so, or when you see it on the site's own address.

## The block in the site's `AGENTS.md`

Later agents work in this repository without this skill, so the rule goes in the site itself. Write the block below into `AGENTS.md` the way `building-without-the-api.md` says for its own block: between its two markers, replaced and not added a second time, with `CLAUDE.md` pointing to `AGENTS.md`. Keep one of the two lines under "Een merge naar `main`", the one that is true for this site, and change it when SolumFlow sets up the dev environment.

```markdown
<!-- solumflow:livegang -->
## Live zetten doet een mens

Een AI zet op deze site een wijziging klaar en zet haar nooit zelf live, ook niet als iemand daarom vraagt en ook niet bij spoed.

- Een release (code en inhoud samen) gaat live als de klant haar in SolumFlow accordeert.
- Een losse codewijziging zet alleen de beheerder live.
- Dus nooit `vercel --prod`, `vercel promote`, `vercel rollback` of `vercel alias`, en niet hetzelfde via het dashboard of de API van de hosting.

Een merge naar `main`:

- gaat meteen live. Een AI pusht of merget daarom nooit naar `main`: zij opent een pull request en laat die staan.
- gaat niet live: de productiebuild wacht tot iemand haar in SolumFlow live zet. Een AI mag mergen als de controles groen zijn en er op `main` geen release wacht die nog niet live is (ook geen teruggestuurde of teruggedraaide), en vraagt daarna de beheerder. Alleen een spoedreparatie die al live staat, mag er dan bij.

Meld een wijziging pas als live wanneer zij op het adres van de site te zien is.
<!-- /solumflow:livegang -->
```
