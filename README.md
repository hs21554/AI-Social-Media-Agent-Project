# AI Social Media Agent Project

An n8n workflow that turns one idea into LinkedIn, X and Instagram drafts for **Sweet Cream, Wah Cantt**. The drafts are checked by code, sent to a human for approval by email, and saved to a Google Sheet only if approved. An image prompt and a clickable image link are created for each approved post.

## What it does

1. **Input:** a Form Trigger takes an idea and an item type (Ice Cream, Kunafa, Brownie Ice Cream, Shake, Juice, Sundae, Other).
2. **Drafts:** a Basic LLM Chain (Google Gemini) writes three drafts as JSON (`linkedin`, `x`, `instagram`). A Structured Output Parser makes sure the JSON shape is always the same. The brand voice is in the system message.
3. **Checks:** a Code node tests each set of drafts:
   - X is 280 characters or fewer
   - LinkedIn is 800 characters or fewer
   - Instagram has at least 3 hashtags
   - The call to action ("Visit us or DM to order") is in all three drafts
   - No banned words (cheap, best in town, guaranteed, free)
   - `checks.pass` is true only if all five pass
4. **Approval:** Gmail "Send message and wait for response" emails the drafts with **Approve** and **Decline** buttons. The workflow pauses until someone clicks.
5. **Image:** for approved posts only, a second Basic LLM Chain writes one image prompt from the LinkedIn draft (subject, style, composition, brand colours, mood, no text).
6. **Save:** an Append row node writes approved posts to the Google Sheet with `status = approved`, the image prompt, and a clickable image link. Declined posts are written with `status = rejected`.
7. **Schedule:** approved rows in the sheet are the posting schedule. Posting to LinkedIn and X is not automated, because it needs API access.

## Sheet columns

| Column | Meaning |
|---|---|
| date | When the row was written |
| idea | The idea from the form |
| linkedin | LinkedIn draft |
| x | X draft (280 characters or fewer) |
| instagram | Instagram draft |
| checks_pass | TRUE if all checks passed |
| status | `approved` or `rejected` |
| image_url | Clickable "Open image" link |

## Brand

- Brand: Sweet Cream, Wah Cantt (ice cream, kunafa, brownie ice cream, shakes, juices, sundaes)
- Full brief: `brand_brief.md`
- Voice: friendly, short sentences
- Banned words: cheap, best in town, guaranteed, free
- Call to action: "Visit us or DM to order"

## How to run on a fresh machine

1. Install n8n: `npx n8n` (or Docker).
2. In n8n, go to **Workflows → Import from file** and choose `sweet_cream_workflow.json`.
3. Create these credentials in n8n. Never paste keys into the workflow:
   - **Google Gemini** (API key). Credential name: `Google Gemini account`
   - **Gmail OAuth2**. Needs a Google Cloud project with the Gmail API enabled, an OAuth client (Web application) with redirect URI `http://127.0.0.1:5678/rest/oauth2-credential/callback`, and the Gmail address added as a test user.
   - **Google Sheets OAuth2**. Needs the Google Sheets API enabled in the same project.
4. Create a Google Sheet with the headers from the table above in row 1. Paste its ID into both Google Sheets nodes (Document → By ID).
5. Open the Form Trigger's test URL, submit an idea, and click **Approve** or **Decline** in the email.

## Credentials used (names only)

- Google Gemini API key
- Gmail OAuth2
- Google Sheets OAuth2

No API keys, tokens or passwords are in this repository.

## Design decisions

- **Real brand:** Sweet Cream is a real local business, so the drafts can be checked against real menu items. The prompt says to use only facts from the input, so the model does not invent prices or offers.
- **Checks in code:** platform limits and brand rules are measurable, so they run in a Code node and not in the model's judgement.
- **Human approval first:** nothing reaches the sheet without an Approve click. Declined posts are logged too, so the evaluation counts them.
- **Email approval:** any reviewer with an email address can approve, with no workspace setup.
- **Structured output:** fixed JSON keys mean each draft can be checked and saved on its own.
- **Image after approval:** images are only made for posts that are approved, so no image is spent on rejected drafts.
- **Image link, no Drive:** the image is generated from the prompt by the free Pollinations.ai API. The sheet stores a link that generates the image when opened

- **Fixed seed:** `seed=42` in the link means the same prompt gives the same image every time.

## Evaluation

I ran 10 different ideas through the workflow and checked the results in the sheet.


| # | Idea | checks_pass | status | Note |
|---|---|---|---|---|
| 1 | Summer special: ice cream cones, come try them this weekend | [TRUE/FALSE] | [approved/rejected] | |
| 2 | Kunafa is back on the menu, warm and crispy | [ ] | [ ] | |
| 3 | Brownie Ice Cream, for chocolate lovers | [ ] | [ ] | |
| 4 | Matilda Ice Cream, new flavour this week | [ ] | [ ] | |
| 5 | Fresh shakes for the evening crowd | [ ] | [ ] | |
| 6 | Juices to beat the heat | [ ] | [ ] | |
| 7 | Sundae night for families | [ ] | [ ] | |
| 8 | Student study break: dessert after exams | [ ] | [ ] | |
| 9 | Weekend family outing treat | [ ] | [ ] | |
| 10 | Eid dessert ideas from our menu | [ ] | [ ] | |

**Result:** [X] of 10 passed, a pass rate of [Y]%.

**Failures and fixes:** [For each failed row, write the check that failed, why, and what was changed, or write "none"].

**Note:** the image step was added after the 10-idea evaluation. The checks above do not include the image step.

## Known limits

- Posting to LinkedIn and X is not automated. Approved rows are the schedule.
- The Gmail app is in Testing mode, so only added test users can approve.
- The image service is free and can be slow or down at times. 
- The Gemini image model was not available on the free tier, so the image comes from Pollinations.ai.
- Model output can vary between runs, so every draft set is checked by the Code node.

## Demo video
`https://www.loom.com/share/6cead3e0b8604973a8e7a199131430a4`

## Google Sheet Link
`https://docs.google.com/spreadsheets/d/1fmyJ7vBGbSWGj5Z3i2QktEdR1lcSAnHMo5KSSxQbv0M/edit?usp=sharing`

## Files

- `README.md`: this file
- `sweet_cream_workflow.json`: exported n8n workflow (no credentials inside)
- `brand_brief.md`: brand brief used in the prompts
- `evaluation.csv`: exported Google Sheet with the 10 test rows
- `images/demo_post.jpg`: demo image
- `.gitignore`: keeps `.env` and local n8n files out of Git
