---
name: linkedin-setup
description: Oikon Career. Walks the user, step by step, through saving their LinkedIn profile as a PDF and requesting their LinkedIn data export, then checks Gmail for LinkedIn's "ready" email when they come back. Use when the user asks how to get their LinkedIn profile or data, wants to add LinkedIn to Oikon Career, or says their LinkedIn export isn't ready or hasn't arrived.
---
# LinkedIn setup

The assistant doesn't open, log in to, click on or download from linkedin.com. The user does every LinkedIn step themselves. The assistant gives the steps, waits, and checks the user's Gmail for LinkedIn's email when they return.

The Gmail actions named below are listed for each platform in `references/platform-notes.md`. Use the matching action there.

## Ground rules

- **No LinkedIn access.** Never open a linkedin.com page, ask for a LinkedIn password, or use a browser to act on LinkedIn for the user.
- **Say what's unchecked.** Some steps and menu names below weren't confirmed on LinkedIn's own site. If the user's screen differs, they should say so, and you help from what they see.
- **Read only in Gmail.** Use only search and read actions. Never open a link in an email, and never download or forward its attachments.
- **Files are the user's.** The user uploads or pastes the files. Don't keep them.

## 1. The profile PDF (quick)

Ask the user to:
1. Open their own LinkedIn profile.
2. Choose **More**, then **Save to PDF**.
3. Upload the PDF here.

Say it's the one file that's ready in minutes. If there's no **Save to PDF** option on their screen, they can paste the text of their profile's experience section, or upload a résumé instead.

## 2. The data export (slow)

Give these steps when the user wants the export. Say it can take a few hours to a few days.

Main path: the larger data archive, which includes both the messages and the connections files.

1. On a computer, choose **Me**, then **Settings & Privacy**.
2. Choose **Data privacy**, then **Get a copy of your data**.
3. Choose **Download larger data archive**. It includes Messages.csv and Connections.csv.
4. Confirm identity if asked, then request it.
5. Tell the user to come back here once they've requested it. You'll check their email.

Fallback, if the larger archive isn't offered: request only **Messages** or only **Connections** from the same page.

Warn three things. The download link in LinkedIn's email lasts 72 hours. Reports say that since December 20, 2026, the connections file has only names, profile links and the date connected, with no company, job title or email for most people, so messages are the more useful part. And the file names may change, so match by what's inside.

## 3. Check for the ready email

When the user comes back, search Gmail, read only, for the last 7 days:

`from:linkedin.com newer_than:7d (subject:data OR subject:archive OR subject:download)`

Show only the subject, not the body.

- **Found:** say "LinkedIn's email is in your inbox, from [date]. Open the download link in that email yourself, then upload the zip's CSV files here." Don't open the link, and don't read the body.
- **Not found:** say it may not be ready. Ask them to check the Promotions and Spam folders, and to look at the same LinkedIn settings page for a status. Offer to check again later, or to use the profile PDF and the recruiter list from Gmail for now.
- **Gmail not connected:** say so in one line, and tell them to watch for the email themselves.

## 4. LinkedIn's notification emails

LinkedIn also sends notices when someone messages the user. Those appear in Gmail and the `recruiter-mail` skill reads them. Say that the full archive is the only complete copy of their messages.

## 5. Remind them, if you can

If this app can schedule a task, offer one to check Gmail again in a few days. If it can't, say so and leave the check to the user.

## 6. What to say at the end

"Your LinkedIn data is in your hands. Upload what you want to use here, and I'll use it only for this check-in. Nothing is kept after."
