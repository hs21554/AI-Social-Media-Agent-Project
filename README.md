# AI Social Media Agent Project

Turns one idea into LinkedIn, X and Instagram drafts for **Sweet Cream, Wah Cantt**. Every draft goes to a human by email before it is saved to the schedule sheet. Built in n8n.

## What it does

1. **Form input:** a person submits an idea and an item type (Form Trigger).
2. **Draft:** a Basic LLM Chain (Google Gemini) writes three drafts as JSON, using the brand voice in its system message.
3. **Check:** a Code node tests each draft against platform and brand rules:
   - X is 280 characters or fewer
   - LinkedIn is 800 characters or fewer
   - Instagram has at least 3 hashtags
   - The call to action is in every draft
   - No banned words
4. **Approval:** Gmail "Send and Wait" emails the drafts with Approve and Decline buttons. The workflow pauses until someone clicks.
5. **Save:** an IF node writes approved drafts to a Google Sheet with `status = approved`, and declined drafts with `status = rejected`.
6. **Schedule:** approved rows in the sheet are the schedule. Posting to LinkedIn and X is not automated, because it needs API access.

## Brand

- Brand: Sweet Cream, Wah Cantt (ice cream, kunafa, brownie ice cream, shakes, juices, sundaes)
- Full brief: `brand_brief.md`
- Voice: friendly, short sentences
- Banned words: cheap, best in town, guaranteed, free
- Call to action: "Visit us or DM to order"

## How to run on a fresh machine

1. Install n8n (`npx n8n`, or Docker).
2. In n8n, go to **Workflows → Import from file** and choose `sweet_cream_workflow.json`.
3. Create these credentials in n8n. Never paste keys into the workflow:
   - **Google Gemini** (API key). Credential name: `Google Gemini account`
   - **Gmail OAuth2**. Needs a Google Cloud project with the Gmail API enabled, an OAuth client (Web application) with redirect URI `http://127.0.0.1:5678/rest/oauth2-credential/callback`, and your Gmail added as a test user.
   - **Google Sheets OAuth2**. Needs the Google Sheets API enabled in the same project.
4. Create a Google Sheet with these headers in row 1: `date`, `idea`, `linkedin`, `x`, `instagram`, `checks_pass`, `status`. Paste its ID into both Google Sheets nodes.
5. Open the Form Trigger's test URL, submit an idea, and click **Approve** or **Decline** in the email.

## Credentials used (names only)

- Google Gemini API key
- Gmail OAuth2
- Google Sheets OAuth2

## Design decisions

- **Brand:** Sweet Cream is a real local business, so the drafts can be checked against real menu items. The prompt tells the model to use only facts from the input, so it does not invent prices or offers.
- **Checks in code:** the platform limits and brand rules can be measured exactly, so the checks run in a Code node and not in the model's head.
- **Human approval:** nothing reaches the sheet without an Approve click. Declined drafts are logged too, so the evaluation counts them.
- **Email for approval:** any reviewer with an email address can approve, with no workspace setup.
- **Structured output:** the model returns fixed JSON keys, so each field can be checked and saved on its own.

## Evaluation

I ran 10 different ideas through the full workflow. Each draft set was checked by the Code node.

**Pass rate = drafts that passed all checks ÷ 10 × 100**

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

**Failures and what I changed:** [describe each failed check, the cause, and the fix, or write "none"].

## Image

[Describe the image step: which model made the images, the prompt pattern used, the sizes, and whether it is in the workflow. If it is not done, say so.]

## Known limits

- Posting to LinkedIn and X is not automated. Approved rows are the schedule.
- Only Gmail test users can approve while the Google app is in Testing mode.
- Model output can vary, so the Code node check runs on every draft.

## Demo video

[Link to the 2-minute demo video]

## Files

- `README.md`: this file
- `sweet_cream_workflow.json`: exported n8n workflow (no credentials inside)
- `brand_brief.md`: brand brief used in the prompt
- `evaluation.csv`: exported Google Sheet with the 10 test rows
- `.gitignore`: keeps `.env` and local n8n files out of Git
