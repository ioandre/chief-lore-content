# Chief Lore Control — claim submissions

Content for [the live case board](https://djsierraaccountabilityreport.com/).

## Send in a claim

[Open the claim form](https://github.com/ioandre/chief-lore-content/issues/new?template=update.yml) (a free GitHub account is needed). Give a short title, a category, what was said, a public https source link and the date if known.

**Claims that pass the automatic checks are published on the website within a few minutes, with the label "Unreviewed · Community".** Nobody reads them first, the site owner has not confirmed them, and a statement being made does not mean its contents are true.

Please keep entries to this person's reported tech, business and career statements, with an exact quote and a public source. Do not include passwords, private contact details, home or work addresses, usernames, or intimate, medical, family or legal-allegation material.

## What is checked automatically

An entry is held back (not published, and not shown anywhere on the site) if it:

- has no valid public https source link, uses a link shortener or an IP address, or has a link or web address in the text
- contains an email address, @username, phone or card-like number, street address, postcode or IP address
- touches medical, sexual, family or legal-allegation topics, contains strong language or slurs, or reads as shouting or spam
- is not written in English (Latin script), is too short or too long, or repeats an existing entry
- comes from an account that has already had 3 entries published in 24 hours, or arrives when 20 have just been published

These checks are software. They will miss things and will sometimes hold harmless entries. Held entries can be fixed by editing the issue (it is checked again every few minutes).

## Taking an entry down

- **Anyone:** use [Report an entry](https://github.com/ioandre/chief-lore-content/issues/new?template=report.yml). When three different people have reported an entry it is hidden automatically.
- **You can also edit or close your own issue.** Closing it removes the entry from the site within a few minutes; editing it re-runs the checks.
- **Site owner:** close the issue, or add a label named `hide`, `spam` or `rejected` to hide one entry. Adding the label `hide-all-community` to any open issue hides every community entry at once (an emergency stop). Removing the label brings them back.

## How it works

The website checks this repository every three minutes. It reads the owner-curated file `claims.json` on `main`, and the open issues made with the claim form. It never downloads or runs code from here: issue text is treated as plain text, screened, and shown escaped. Community entries appear after the owner-confirmed ones and are numbered C plus the issue number. Entries are shown without the submitter's name, but the linked GitHub issue is public.

Only the site owner can change `claims.json`, the website code or the server. Pull requests and GitHub Actions are disabled.

## Owner-curated entries (`claims.json`)

The outer file is a JSON array. Each entry has `id`, `source`, `category`, `title`, `claim`, `aside` and `status`. Optional fields: `source_url` (HTTPS only) and `statement_date` (YYYY-MM-DD). IDs are unique positive integers below 100000 (higher numbers are reserved for community entries); preserve existing IDs. Categories are Retail, Careers, Tech, Operations and Internet lore; community entries can only use these. Statuses are `unverified`, `owner-confirmed`, `disputed` and `corrected`. Mark an entry `owner-confirmed` only after checking that the statement was made; that is not verification of the story itself. Invalid JSON, duplicate IDs, unknown fields or unsafe links stop publication of the owner file and leave the last working site online. To undo a change, revert its commit.

The original 27 entries are owner-confirmed paraphrases of selected statements from a community list. Original list item numbers are retained; they are not independently authenticated recordings.
