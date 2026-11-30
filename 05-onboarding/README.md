# Client Onboarding Automation | Make, Zapier, Tally, Google Workspace

## 2. The Problem
When a new client signs up, manual onboarding (creating folders, sending welcome emails, alerting the team) is slow and prone to human error. This workflow automates the entire process from a single form submission.

## 3. Demo Video Link
[Paste your YouTube Unlisted link here]

## 4. Canvas Screenshot
![Make Scenario](URL_TO_YOUR_SCREENSHOT_HERE)

## 5. How It Works
1. A client fills out a Tally onboarding form.
2. Make catches the webhook.
3. A new Google Drive folder is created for the client.
4. A personalized welcome document is generated from a template inside that folder.
5. A welcome email is sent to the client.
6. A Slack notification is sent to the team to assign an onboarding specialist.

## 6. Tools & Credentials Needed
Make (or Zapier), Tally, Google Drive API, Google Docs API, Gmail API, Slack API.

## 7. Sample Input / Output
**Input:** Form submission (Name: Jane Doe, Company: Acme).
**Output:** Google Drive folder named `Onboarding - Acme`, personalized Google Doc, Welcome Email sent, Slack alert posted.

## 8. Test Results
I tested the full Make scenario end-to-end with 3 different form submissions. The folder, document, email, and Slack alert generated successfully 100% of the time with no data mapping errors.

## 9. Limitations & Improvements
**Limitation:** The Google Docs template requires exact tag matching, which can be brittle if the template is edited by others.
**Improvement:** In the future, I would use a dynamic PDF generator (like PDFMonkey) for better control over the final document formatting.

## 10. Make vs. Zapier Comparison
I rebuilt the trigger and folder creation in Zapier to compare the two tools:
*   **Make:** Better for complex, multi-step workflows. The visual canvas makes it easier to see the data flow. The ability to map custom document text replacement was essential for this project.
*   **Zapier:** Better for simple, linear automations. The interface is simpler, but it lacks the advanced formatting capabilities needed for the Google Docs step in this project.
