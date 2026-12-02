# Chief Lore Control — claim submissions

Content for [the live case board](https://djsierraaccountabilityreport.com/).

## Submit a claim

[Open the claim form](https://github.com/ioandre/chief-lore-content/issues/new?template=update.yml). Supply what was said, its context and a public source. Submissions are public and do not appear on the website automatically.

Only the site owner can approve and publish entries. Public contributors have no write access to repository files, website code or the server. Pull requests and GitHub Actions are disabled. The website never downloads or executes repository scripts: it reads only validated plain-text entries from claims.json on main.

Keep submissions to this person's reported tech, business and career statements. Include the exact quote, public source URL, and date or recording timestamp when available. Do not include passwords, private contact details, intimate/medical/family information, or personal legal allegations. A statement being made does not mean its contents are true.

## Owner: approve and publish

1. Review the submitted claim and its source. Do not accept unsupported or unrelated content.
2. Add the accepted entry to claims.json using GitHub's pencil button, and commit to main.
3. Close the submission with a note that it has been added. A label or closed issue alone does not publish it.

The Dell checks the accepted content every three minutes. The site shows its content publication time and revision under **Updates and corrections**. No computer needs to remain signed in.

## Content format (owner only)

The outer file is a JSON array. Each entry has id, source, category, title, claim, aside and status. Optional fields: source_url (HTTPS only) and statement_date (YYYY-MM-DD).

Preserve existing IDs; use a new unused positive integer for each addition. Existing categories are Retail, Careers, Tech, Operations and Internet lore. Statuses are unverified, owner-confirmed, disputed and corrected. Mark attribution owner-confirmed only after checking that the statement was made; this is not verification of the story itself.

Plain text is escaped. Invalid JSON, duplicate IDs, unknown fields, unsafe source links and oversized submissions stop publication and leave the last working site online. No HTML, CSS, JavaScript, template or server setting is imported from this repository. To undo a content change, revert its commit or restore an earlier claims.json.

The original 27 entries are owner-confirmed paraphrases of selected statements from a community list. Original list item numbers are retained; they are not independently authenticated recordings.
