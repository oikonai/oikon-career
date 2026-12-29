# Oikon Career

See every recruiter who has written to you, what they wanted, and what they offered. Oikon Career reads your Gmail, and your LinkedIn export if you add one, and lists each recruiter with their role, pay and whether you replied.

It also gives you a short check-in on the job you have, for people who aren't job hunting. Staying where you are is a perfectly good answer.

It only works from your facts. It never adds skills, employers, dates or numbers you didn't give it, and it never asks for your age, photo, health, nationality, family status, home address or phone number.

Career is a set of instructions for an AI assistant, plus Gmail and Google Calendar. It works with Claude, and with Codex and ChatGPT. Each platform's action names and setup steps are in the `references/platform-notes.md` file inside each skill folder.

## Use it

1. Add the plugin. Connect Gmail if you want recruiter mail and last contacts. Google Calendar is optional.
2. Say "Give me my recruiter list" or "Give me my career check-in". The recruiter list needs only Gmail. The check-in offers a list first, then asks for something to sharpen it: a résumé, your LinkedIn profile saved as a PDF (More, then Save to PDF), or a LinkedIn data export. Then eight quick questions. Skip any you like. LinkedIn can't be connected directly, so those files are how it reads your profile.
3. You get what stands out, two or three moves, and one thing to do this month.
4. It also gives you a short **Career notes** block. Keep it somewhere private and paste it in next time, so it can tell what has changed.

For a LinkedIn data export, ask "How do I get my LinkedIn data?" It gives you the steps, you do them on LinkedIn, and it checks your email for LinkedIn's ready message. The assistant never opens LinkedIn for you.

Things to ask:

- "Give me my career check-in"
- "Which recruiters have written to me, and what did they want?"
- "How do I get my LinkedIn data export?"
- "Has my LinkedIn export arrived?"
- "Who should I say hello to?"
- "Is it time to ask for a raise, or to leave?"

**Use your own account and mailbox, not ones your employer runs.** Your employer may be able to see what's in theirs.

## Try it without connecting anything

Paste the text of [examples/sample-career.md](examples/sample-career.md) into a chat and ask "Give me my recruiter list and a career check-in from this sample". Everything in it is made up, and nothing is connected. The recruiter list should set the $400,000 fee email aside as a likely scam.

## What it won't do

- Apply for jobs, search job boards or write your résumé.
- Send anything. It writes a message for you to copy.
- Connect to LinkedIn. LinkedIn doesn't share who you know with other apps, so you share a PDF or a data export you download yourself, and name the people who matter.
- Score your profile or compare you with your network.
- Look people up, or go through your inbox for contacts.
- Give legal, tax or financial advice.

## If something goes wrong

- **No recruiter mail found:** it searches the last 12 months of Gmail, including the Promotions and Social tabs, for common recruiter wording. Paste in one it missed. Messages sent only inside LinkedIn don't show up unless LinkedIn emails you their text.
- **A last contact is wrong:** it only sees this mailbox and calendar. Tell it the right date.
- **It starts from scratch every time:** paste your Career notes into the chat, or put them in the custom or project instructions of your assistant if you use one only for this.
- **Something else:** open an [issue](https://github.com/oikonai/oikon-career/issues) or write to support@oikon.ai. Leave out private details, because issues are public.

## Your data

- Oikon Career is a set of instructions plus pointers to Gmail and Google Calendar. It has no server, no account and no tracking of its own. It sends nothing to Oikon.
- Your mail and calendar go from Google to your assistant through those apps, under the settings of your account there.
- Google's apps can also send mail and change events. The plugin tells the assistant to only search and read. You can also turn off the other actions in the app's settings.
- It saves nothing. You keep your own notes.

See the [privacy policy](PRIVACY.md).

## Commits and releases

Commit messages and pull request titles follow [Conventional Commits](https://www.conventionalcommits.org/), for example `feat: add a weekly digest` or `fix: stop repeating adverts`. Pull requests are squash-merged, so the PR title becomes the commit message on `main`. A check named "PR title" fails when the title is not conventional.

Releases use [release-please](https://github.com/googleapis/release-please). After commits land on `main`, it opens a release PR that sets the next version (from `feat`, `fix` and `!` breaking changes) in the plugin manifests and updates `CHANGELOG.md`. Merging that PR creates the `vX.Y.Z` tag and the GitHub release.


Made by [Oikon](https://oikon.ai). MIT license. Not connected with LinkedIn or Google.
