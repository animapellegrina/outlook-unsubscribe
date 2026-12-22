# One-Click Unsubscribe for Outlook

An Outlook add-in that puts an **Unsubscribe** button on every email you open.
Click it and a small panel shows who sent the email and how they let you unsubscribe.
Click **Unsubscribe** in the panel and it's handled for you.

![icon](assets/icon-128.png)

## What it does

Newsletters and marketing emails carry hidden unsubscribe information in their
headers (`List-Unsubscribe`). The add-in reads only those headers and the sender's
name — never the message body — and then:

| What the panel shows | What happens |
|---|---|
| ⚡ Instant unsubscribe | Done in the background (RFC 8058 one-click). Most large senders support this. |
| ✉️ Unsubscribes by email | A ready-made unsubscribe email opens. You click Send. |
| 🔗 Opens the sender's page | The sender's unsubscribe page opens. Confirm there if it asks. |
| 🚫 No unsubscribe option | Nothing to do — use Outlook's Block or Report junk instead. |

It also keeps a short "Recently unsubscribed" list, and warns you if a sender you
already unsubscribed from keeps writing.

Nothing is sent anywhere except to the sender's own unsubscribe address.

## Will it work for me?

**Yes** if your mailbox is hosted by Microsoft:
- @outlook.com, @hotmail.com, @live.com, @msn.com
- Work or school Microsoft 365 accounts (unless your IT admin blocks custom add-ins)

It works in the new Outlook for Windows, Outlook on the web, classic Outlook for
Windows, and Outlook for Mac.

**No** if you read Gmail, Yahoo, iCloud or other IMAP/POP mail inside the Outlook
app — Microsoft doesn't run add-ins on those accounts. It also doesn't run on the
Outlook phone apps.

## Install (about 2 minutes)

You can use the copy that's already hosted here — no account or setup needed.

1. Download [`manifest.xml`](https://raw.githubusercontent.com/animapellegrina/outlook-unsubscribe/main/manifest.xml)
   (right-click the link → **Save link as…**).
2. Go to **https://aka.ms/olksideload** and sign in with your Outlook account.
3. In the window that opens, choose **My add-ins**. Under **Custom Addins**, click
   **Add a custom add-in → Add from File…** and pick the `manifest.xml` you downloaded.
   Confirm the warning about custom add-ins.
4. Open any newsletter. Click **Unsubscribe** on the ribbon (in the new Outlook and on
   the web it may be under the **Apps** button or the **…** menu).

Once installed, it shows up in every Outlook you sign in to with that account.

**To remove it:** go back to https://aka.ms/olksideload → **My add-ins**, find
*One-Click Unsubscribe* under Custom Addins, and choose **Remove**.

## Host your own copy (optional)

If you'd rather not depend on this copy:

1. Fork this repository (or download it and upload the files to a new public repo).
2. In your repo, go to **Settings → Pages**, set the branch to **main**, and save.
   Your site will be at `https://YOUR-NAME.github.io/outlook-unsubscribe`.
3. In `manifest.xml`, replace every `https://animapellegrina.github.io/outlook-unsubscribe`
   with your own address, and change the `<Id>` to a new GUID
   (any online GUID generator works).
4. Install your `manifest.xml` as in the steps above.

## Files

- `manifest.xml` — tells Outlook where the add-in lives and adds the ribbon button
- `taskpane.html` — the panel (HTML, CSS and JavaScript in one file)
- `assets/` — icons

## Tips

- Unsubscribing stops new emails; it doesn't remove old ones. To clear a sender's
  old emails, right-click one and choose **Sweep**.
- Senders can take a few days to stop.
- Don't unsubscribe from obvious spam — it confirms your address is active.
  Use **Report junk** instead.

## Report a problem or suggest an idea

Open the **[Issues](https://github.com/animapellegrina/outlook-unsubscribe/issues)** tab
and click **New issue**. Please say which Outlook you use (new Outlook for Windows,
classic Outlook, Outlook on the web, or Mac) and what happened. A screenshot helps.

## License

Free to use, copy and modify.
