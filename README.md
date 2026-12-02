# Chief Lore Control — community archive

Content for [the live case board](https://djsierraaccountabilityreport.com/).
The website is hosted separately. This repository holds the public entries, not server access or website code.

## Suggest an update

Use **Issues → New issue** for a proposed addition or correction. Include the exact wording, a public source, and the date if known. Issues are proposals: opening one does not publish it to the website.

To edit directly, open **claims.json**, click the pencil, make your change, and choose **Propose changes / Create pull request**. You do not need access to the web server. A maintainer reviews and merges the pull request into `main`. The website checks `main` every three minutes; allow around five minutes for a merged change to appear.

## Entry format

```json
{
  "id": 28,
  "source": "Public post or recording; include a timestamp if relevant",
  "category": "Tech",
  "title": "Short descriptive heading",
  "claim": "A faithful paraphrase of what was said, attributed to its source.",
  "aside": "An optional-in-spirit but required-in-format editorial side note.",
  "status": "unverified",
  "source_url": "https://example.com/public-source",
  "statement_date": "2026-12-02"
}
```

`source_url` and `statement_date` are optional; omit them when unknown. All other fields are required. The outer file is a JSON array. Use commas between entries. Plain text only; HTML is displayed as text.

- Keep an existing `id` unchanged, even when moving the entry. This preserves links from the live site. Use a new unused positive integer for additions; never recycle deleted IDs.
- Existing categories: Retail, Careers, Tech, Operations, Internet lore.
- Status options: `unverified`, `owner-confirmed`, `disputed`, `corrected`.
- **Start new entries as `unverified`.** Only the site owner should mark attribution `owner-confirmed`. This means the owner confirms the statement was made; it does not establish that the statement is true.
- Preserve uncertainty and the distinction between a reported statement, evidence, and commentary.
- Do not include passwords, private contact details, intimate/medical/family information, or personal legal allegations. Keep to the archive's tech, business and career scope.
- Submissions, commits and revision history here are public. Link public sources only. Do not upload the private source document.

## Publication and recovery

Only the `claims.json` file on `main` is read by the website. The server never downloads or executes scripts from this repository. Invalid JSON, duplicate IDs, missing fields or unsafe source links stop publication and leave the previous version online. There is a limit of 500 entries and 1 MB per file.

To undo content, revert the relevant commit or restore the previous `claims.json` using GitHub. The next successful check republishes that version. The site shows its content publication time and revision in **Updates and corrections**.

The original 27 entries are owner-confirmed paraphrases of selected statements from a community list. Original source-list item numbers are retained; they are not independently authenticated source recordings.
