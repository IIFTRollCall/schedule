# Roll Call schedule feed

This repository is where the official IIFT weekly timetable reaches every Roll Call app (Android 4.4.2+, iPhone 1.3.2+). The apps read `latest.json` from

**https://iiftrollcall.github.io/schedule/latest.json**

and import the files it lists. Nobody forwards JSON files on WhatsApp any more.

> **Never rename** the `iiftrollcall` organization, this `schedule` repository, or its `main` branch, and never turn GitHub Pages off. That address is built into every installed app.

---

## The one link for students

**https://iiftrollcall.github.io/schedule/** is the link to share: in the class group, on a poster, with a new batch. On an Android phone it offers the newest APK, on an iPhone the iPhone app with its three steps, and on a laptop a QR code to scan. Below that, anyone can read the published weeks and exams, section by section.

It keeps itself up to date: publishing a week or a new Android app changes it too. The iPhone app's address is the one thing it can't work out, so it is in `links.json`:

```json
{ "iphone": "https://iiftrollcall.netlify.app/" }
```

Change that only if the iPhone app really moves. Students' marks belong to its address: at a new address they would start empty.

---

## Once: turn on one-click publishing (3 minutes, on the maintainer's own laptop)

1. Open the publisher page: https://iiftrollcall.github.io/schedule/publisher.html and bookmark it.
2. Open **one-click** in the menu and follow its four steps. They make a GitHub **token**: a password that can only change this repository. Most of GitHub's form is filled in for you; you choose **Only select repositories → schedule** and check that **Contents** says **Read and write**.
3. Paste the token and click **turn it on**. The page tests it, and changes nothing students see.

The token lives in that browser only and lasts a year; the page warns you three weeks before it ends. **Never** send it to anyone: each maintainer makes their own. Laptop lost or sold? Delete the token on GitHub (your picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens**): it stops working at once.

(Also once, if it isn't there yet: **Add file → Create new file**, name it `.nojekyll`, leave it empty, **Commit changes**. The site then updates faster.)

## Every week

1. **Claude:** give it `weekly_schedule_to_json_prompt.md` with this week's .xlsx and the PDF. Download the JSON. (Last week's JSON is no longer needed.)
2. **The publisher page:** drop the JSON in. The week fills the page as a table (or a day by day grid), and the review sits beside it (above it on a phone or tablet). Read what it says:
   - **to do:** what still stands between you and publishing. Click a line to jump to it;
   - **answer this first:** a course or professor that might be the same as a published one. Pick an answer. If you're not sure, look at the sheet's footer;
   - **corrected to match the published weeks:** spellings the page put back by itself. A respelled course code would make a second subject on every phone;
   - the **checks**: a red box stops you; a yellow box is worth a look ("claude wasn't sure: ..." lines are Claude's own doubts); a yellow box with a checkbox needs you to tick it; a yellow box with a text box needs you to type the number it asks for;
   - for a revised sheet, **changed since the published version**;
   - the **notes students will see**: every student sees the first 8, so make sure they read well;
   - **what students will see:** the week itself, for everyone or one section. The lit A, B and C show who each class is for. Compare it with IIFT's sheet. In a revised sheet, changed classes are marked, and **changed** shows only those.
3. Click **publish**. The page puts both files on GitHub in one go and says **live ✓** when phones can get them (1 to 5 minutes). You can close the page meanwhile.

Optional: post one line in the class group, for example "week 8 is out, open roll call".

**A revised sheet in the middle of the week:** the same steps. The publisher names it `-r2`, `-r3` by itself, and students see what changed.

**Exam schedules** (sent by mail, no week number): convert them with `exam_schedule_to_json_prompt.md` and publish them the same way. The publisher asks what the sheet is: **mid-term exams**, **end-term exams** or **something else** (a one-off extra sheet). It never picks an exam schedule that is already published for you: to revise one, click **mid-term exams** or **end-term exams** yourself. If the revision takes exams or quizzes away, it asks you to tick that this is right. A sheet with ordinary classes in it starts on **something else**: it's probably a week whose number Claude left out, so ask Claude to add it.

**Names in a new trimester:** there is nothing published to compare with, so the first sheet's spellings become the ones every later week is corrected to. Read its course list carefully.

**A new trimester:** publish its first sheet as usual, after the last exam of the old one. There is nothing else to do: the publisher reads the trimester from the sheet, and each student's app starts it by itself once their old trimester is over, keeping every mark under more → trimesters. Students only answer which electives they take. (Before Android 4.8.1 and iPhone 1.7.0 the app asks the student first.) The publisher stops a sheet that still has the old trimester on it, and asks you if you publish before the old trimester has ended.

**A sheet for an older trimester** than the feed's is usually a mistake in its "trimester": ask Claude to fix it. It is right only in two cases: a new batch's first trimester after the old batch's last (trimester 4 after 6), or undoing a mistaken "starts trimester 6". Then type the trimester's number in the box to publish it. The newer trimester's files leave the list. Students whose app already moved to the newer trimester don't get the sheet by themselves: send it in the class group and ask them to import it by hand.

## A new Android app

The maintainer releases it from the private apps repository on GitHub: **Actions → publish → Run workflow**, after trying the test APK from its **Releases** page on their own phone. That puts the very same file here and tells every older app. From 4.7.0 on, apps download and install it themselves (Android asks each student once to allow it); older ones open the link in the browser.

**By hand**, if GitHub's way isn't available:

1. In the `android-native` folder, double-click **Build Roll Call.cmd** on the build laptop. `RollCall-<version>.apk` appears on the Desktop.
2. Install it on your own phone first, over the app you have.
3. On the publisher page open **android app** in the menu, drop the APK in and click **publish**. The page checks that it is Roll Call, newer than the last one and signed with the same key, puts it on the site, and gives you a message to copy into the class group.

Use one way or the other for a version, not both. To undo a release, release the undone app with higher version numbers: phones never go back to a lower one.

If it says the APK is **signed with a different key**, don't share that APK: it can't install over the app students have, and uninstalling deletes their attendance. Build it on the usual laptop.

## Without a token (the by-hand way)

If one-click publishing is off, the button is **make the files**, and the page shows the steps:

1. Click **make the files**.
2. **Upload the week's file.** Click **download T5-W08-r1.json** (the name changes each week), open the **upload page** link, drag the file in and click **Commit changes**. The name must be exactly what the page shows: if your browser saved it as `T5-W08-r1 (1).json`, rename it first.
3. **Replace latest.json.** Click **copy latest.json**, open the **latest.json on github** link, click in the text, press **ctrl+a** (cmd+a on a Mac) and **ctrl+v**, then click **Commit changes** twice. (The very first time this step is called **create latest.json**: just paste.)
4. Click **check it's live** and wait for **live ✓**.

If you close the page halfway, open it again: it remembers the files it made. It won't make new files until all of them are on the site; if you never uploaded them, click **forget these files**.

## If the publisher stops you

| it says | do this |
|---|---|
| "someone published from another computer or browser" | Nothing was published. The page has read the feed again: look at the checks once more and click **publish**. |
| "the token is no longer valid" or "this token can't change the schedule" | Click **new token** and make another (2 minutes). Check **schedule** is picked and **Contents** is **Read and write**. |
| "the internet dropped at the very end" | Click **check it's live** before anything else: it may have arrived. |
| "the published weeks couldn't be loaded" | Names weren't compared. Wait a minute and reload the page. |
| "don't overlap the published week N" | Claude kept last week's number. Ask Claude to fix the week number. |
| "overlap the published week N" | This is last week's sheet (or last week's dates) with a new week number. Ask Claude again with this week's .xlsx and PDF. |
| "classes are dated in the published week N" | Some classes in this sheet are dated in another week. Tick only if that's right; otherwise ask Claude to fix the dates. |
| "the published week N has this class too" | The class is in two weeks now. Brought forward? Publish this sheet, then week N again without it. Otherwise the class number here is wrong: ask Claude to check it. |
| "has this class on a day that's gone by ... was it put off?" | Tick only if that class wasn't held. If it was, the class number in this sheet is wrong. |
| "this revision doesn't have ... any more, but the published week N still does" | Phones show the class in week N again. If it's called off for good, publish week N without it as well. |
| "the sheet's trimester ... is too long" | The apps read only the first 40 characters. Ask Claude to write just the trimester, like "V". |
| "older than the feed's trimester" | See "A sheet for an older trimester" above. Type the number only for a new batch or to undo a mistaken switch. |
| "takes away an exam or quiz" | Tick only if those exams or quizzes really were cancelled. Otherwise ask Claude for the full exam sheet. |
| "github's own copy of latest.json couldn't be read" | GitHub lets the page read it 60 times an hour, or your network blocks it. Click **try again** in a few minutes. Tick the box only if you're sure nobody published from another computer or browser in the last 10 minutes. |
| "isn't on the site as latest.json lists it" (red box at the top) | That file was never uploaded, or went up under another name. Upload the copy you downloaded with exactly the name shown. No copy? Drop that sheet's JSON on the page and click **download ... again**. |
| "doesn't list ... was never published" | Someone published from another computer or browser on top of an older list, so your files never went out. Drop your JSON on the page again and make new files. |
| "written as 9.3 without quotes" | Ask Claude to put every time, date and room in quotes. |
| "exactly the file already published" | Nothing to do: it's already out. |
| "the files made here at ... aren't on github yet" or "aren't all on the site yet" | Finish steps 3 to 5 on the page for those files, or click **forget these files** if you never uploaded them. |
| "couldn't reach github" | Check your internet and click **try again**. Never start over: wait until GitHub can be reached. |
| "isn't on the site" | latest.json went up but the week's file didn't, or went up under another name. Upload it with exactly the name shown, then click **check it's live** again. "as made here" means a changed copy went up (opened and saved in another app): upload the downloaded file as it is. |
| "the paste went wrong" | Open latest.json on GitHub again, select everything, paste and click **Commit changes**. |
| "can't be built on" | latest.json on GitHub is broken. Load a good copy (see "Fixing a mistake"). |
| "newer than this copy of the publisher page" | You're using a downloaded copy. Open the page on the site instead. |
| "already published as" | That exact file is already up in another slot. If that slot was wrong, take it off the list under **weeks** first. |
| "the live feed says it has moved" or "impossible sequence number" | Someone edited latest.json by hand. Ask the other owner what happened before publishing; see "Fixing a mistake". |

## Fixing a mistake

Publish forward: correct the JSON and publish it again; it becomes the next revision. **Don't** restore an old `latest.json` from the history: the apps ignore any `latest.json` older than one they've already seen, and the next publish would build on the old list. If something looks badly wrong, ask in the class group for students to hold on, then publish the fix.

A file published in the wrong slot can be taken off the list: open **weeks**, click **take off** in its row, then **publish only these changes**. That stops new installs getting it; students who already have it keep its classes until a corrected sheet replaces them.

If the account was ever taken over: after getting it back (and changing passwords), open the publisher. Check **message and recap**, **android app** and **weeks**, and clear or take off anything you didn't publish, then publish that. Delete every token you don't know on GitHub. If the feed is broken, the publisher asks you to load a good copy instead: open latest.json in the repository, click **History**, open the last good version, download it, and load it in the publisher. The new latest.json is then numbered above the broken one (when its number can still be read), so phones that already took the bad one accept the fix.

## Other things the publisher page can do

- **The trimester recap** (under **message and recap**): when a trimester is over, tick "trimester 5 is over: offer the recap", pick the day it starts, then **publish only these changes**. From that day every student sees "your trimester 5 recap" on Home: a short story of their own attendance, made on their phone, with a card to share. Do it after the last class, so people have marked everything. Students need the newest app (iPhone 1.5.0, Android 4.6.0). Leave it on; it goes away by itself when they move to the next trimester.
- **Message for everyone** (under **message and recap**): one line on every student's Home until a date you pick (a week ahead unless you change it), for example "no classes on monday 20 oct (diwali)". Then click **publish only these changes** (without a token: **make latest.json with only these changes**, and the last two steps by hand). Changing only the date doesn't show it again to students who dismissed it.
- **Android app version** (under **android app**): publishing an APK fills this in by itself (see "A new Android app"). Type it only if you shared the APK another way: its version, code and a link on the club's GitHub. Older APKs then show "roll call x.y.z is out". The page refuses a link anywhere else, or one with "%" or ".." in it (the apps would ignore it).
- **Look at any published week,** or download its file: under **weeks**.
- **Take a file off the list:** see "Fixing a mistake".
- **Shortcuts on a laptop:** ctrl+K (cmd+K on a Mac) finds any command, week or class. ctrl+enter publishes, U adds a JSON, R reads the feed again, / filters the classes, 1 to 5 switch pages, [ folds the menu.

## Files here

| file | what it is |
|---|---|
| `latest.json` | the list of current files (made by the publisher; never edit by hand) |
| `T5-W07-r1.json`… | the published weekly sheets (never edited; a revision is a new file) |
| `publisher.html` | the publisher page (use it on the site; a downloaded copy works but can go out of date) |
| `app/` | the Android APKs, and the fingerprint of the key they are signed with (`signing-key.txt`; never edit it) |
| `.nojekyll` | an empty file that makes the site update faster (see "Once") |
| `weekly_schedule_to_json_prompt.md` | the Claude prompt for weekly sheets |
| `exam_schedule_to_json_prompt.md` | the Claude prompt for exam schedules |
| `FEED_FORMAT.md` | the exact format the apps read (for whoever changes the apps) |

Old weeks can stay. Each file is about 50 KB.

## Who owns this, and the yearly handover

- The **organization** owns the repository, not a person. Keep **at least two owners**, each signing in with their own GitHub account and two-factor login switched on: the maintainer, the successor, and ideally a faculty adviser or alum as a long-term owner.
- Turn on two-factor login for everyone: Organization **Settings → Authentication security → Require two-factor authentication**.
- **Handover, in the last trimester:**
  1. Invite the successor as an **Owner** (Organization → People → Invite). They make their own token on their own laptop.
  2. Give them the signing key privately: the file `%LOCALAPPDATA%\RollCall\signing\rollcall.keystore` on the build laptop, to put in the same place on theirs. Never in a repository file or a group (on GitHub it lives only as a secret of the private apps repository).
  3. Hand over the apps too: the private apps repository, its three secrets, and the Netlify account behind `iiftrollcall.netlify.app`. They belong to a person, not to this organization, and without them nobody can update either app. The steps are in that repository's README.
  4. The successor publishes two real weeks while you watch, including one revision.
  5. Walk them through this README and the publisher page.
  6. Before you leave, delete your token and remove yourself (or stay on as an alum owner if you're happy to).
- **If the maintainer disappears:** any other owner adds a new maintainer the same day. Until then, the apps keep the timetable they have, and students can still import files by hand.
