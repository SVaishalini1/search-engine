# Offline TechSearch team review

Download [techsearch-study-review.html](techsearch-study-review.html) using **Download raw file** on GitHub, or pull the repo and open `docs/team-review/techsearch-study-review.html` in your browser. The page runs offline without a server or an API key. It contains 50 frozen Development queries and 1,085 query–document pairs across 1,037 documents.

1. Select your assigned query and open a document title. Read the frozen query interpretation and the source preview.
2. Add a comment if needed, then choose a grade from 0 to 3 or **Cannot judge**. **Cannot judge** leaves the pair pending.
3. Use **Export review JSON** to back up your work and send it to the study coordinator privately. The browser saves progress locally. If you switch browsers or download the page to another location, use **Import review JSON** to restore your backup.

The coordinator can import multiple exports into the same review page. Identical entries count once. Conflicts keep the existing grade until someone checks the source and edits it. Keep exported grades and comments out of Git. The complete comparison runs from a checkout with the matching saved release and rankings. [Scoring and review instructions](../GROQ_V3.md#compare-the-complete-review)

The GitHub copy omits two literal sample key bodies from one MDN document. It retains the code around them, source attribution, original-source link and every frozen query and pair ID. Review JSON is compatible with the local copy. [Source attribution](../ATTRIBUTION.md)

## Verification evidence

- [TechSearch Team Explanation Evidence ZIP](TechSearch_Team_Explanation_Evidence.zip) contains the seven guides, 11 screenshots and a source snapshot. Open `PROJECT_FACTS.md` after extracting it.
- [Evidence package verification](evidence-package-verification.json) records the checked ZIP checksum, file counts and integrity checks. The `archive` field refers to the original local copy. The ZIP here has the same bytes.
- [Study review browser verification](study-review-browser-verification.json) records the earlier grading, persistence and import/export checks on the local study page. The shared copy was also opened offline to check the query list and the affected source preview. No study grades were created.
