# MailForge

**A temporary inbox that shows you the verification code inside the page.** Open it, copy the address it makes, paste it into whatever site you are signing up on, and the email arrives here on its own with the code pulled out and ready to copy.

عربي: إيميل مؤقت في ثانية، تشغله، تنسخ العنوان، تحطه في الموقع اللي بتسجل فيه، والرسالة بتوصل لوحدها في الصفحة والكود بيظهر جاهز للنسخ. مفيش حساب، ومفيش سيرفر، ومفيش أي حاجة من جهازك بتترفع.

**[Open Mail Forge](https://josam999.github.io/MailForge/)** · [How it works](#how-it-works) · [Limitations](#limitations)

It is one HTML file. There is nothing to install, no account, no server of ours in the middle, and nothing is uploaded. The address is kept in the browser's local storage, so coming back to the page brings back the same inbox.

## What it does

| | |
| --- | --- |
| **عنوان جديد في ثانية** | The page makes a working address as soon as it opens. One tap on **عنوان جديد / New address** throws it away and makes another. |
| **نسخ بدوسة** | Copy the address from the card, and copy the code from inside the message. Falls back to the old copy method on browsers that block the clipboard API. |
| **تعديل الاسم** | Type the part before the `@` yourself instead of the random one. If the name is taken, the service adds digits and the page shows what you actually got. |
| **وارد بيتحدث لوحده** | The inbox asks for new mail every 6 seconds. It stops while the tab is hidden and refreshes the moment you come back, so it is not hammering the service in the background. |
| **عرض الرسالة** | Subject, sender, recipient, time and the body as it was actually sent, in a white reading card. Attachments show as a count. |
| **استخراج الكود** | The code is pulled out of the subject and the body and shown in a banner at the top of the message with its own copy button. |
| **مسح رسالة** | Delete a message from inside it. |
| **تحذير واضح** | The page says, in Arabic and English, that the inbox is public and that many sites refuse these addresses. |
| **عربي الأول** | Arabic first with the English beside it, right to left, dark, built for a phone at 390px wide. |

## How the code is found

The page reads the subject and the plain text of the message and collects every candidate: a run of 4 to 8 digits, or a 5 to 8 character code with both letters and digits. Arabic-Indic digits (`٠١٢٣٤٥٦٧٨٩`) are converted first, so a code written in Arabic digits is found the same way.

Candidates are then ranked by what surrounds them. A number within about 90 characters of `code`, `OTP`, `pin`, `passcode`, `verification`, `token`, `كود`, `رمز`, `تحقق` or `تأكيد` comes first. A four-digit year between 1900 and 2100 is never treated as a code, and neither is a run of zeros. Only candidates that sit next to a code word are shown, best first, up to three.

That is why the Vercel message below shows one code and not the date in its footer.

## How it works

No libraries, no build step, no framework: `index.html` is the whole app.

Mail is received through the **Guerrilla Mail API** at `api.guerrillamail.com`. It is the reason this can exist without a server: the API answers with `access-control-allow-origin: *`, so a page on GitHub Pages is allowed to call it directly from the browser. There is no proxy and no backend of ours holding anyone's mail.

| Step | Call |
| --- | --- |
| Make an address | `get_email_address` returns the address and a `sid_token` that identifies the session |
| Rename it | `set_email_user` with the name you type |
| Throw it away | `forget_me` returns a fresh address |
| Read the inbox | `get_email_list` every 6 seconds |
| Open a message | `fetch_email` for the full body |
| Delete a message | `del_email` |

Message bodies are HTML from strangers, so they are cleaned before they are shown: `script`, `style`, `iframe`, `object`, `embed`, `form`, `input` and the rest of the dangerous tags are removed, every `on*` attribute is dropped, `javascript:` links are dropped, and what remains is rendered inside a shadow root so a message's CSS cannot rearrange the app around it. Links open in a new tab.

The address, the session token and the ids of the messages you have opened are the only things stored, all in `localStorage` on the device.

## Tested end to end

Not just "the page loads": a real code from a real site.

1. The live page made the address `lxctrfvq@guerrillamailblock.com` on its own.
2. That address was used on Vercel's signup. Vercel accepted it and sent **"303631 is your Vercel sign up code"** from `registration@vercel.com`.
3. The page picked the message up by itself, and opening it showed `303631` in the code banner with a copy button.

The same run was repeated on a second address (`wigfgcee@guerrillamailblock.com`) to check the tightened code detection: one code shown, `416342`, and the year in the footer ignored.

## Limitations

- **The inbox is public.** Anyone who knows the address can open it and read everything in it. Never use it for anything private, and never for a password reset on an account you care about.
- **Many sites refuse these addresses.** In testing, Vercel accepted the address and emailed the code, while Notion answered "We could not reach the email address you provided" and would not send anything. That is the honest hit rate: some sites take it, some do not, and there is nothing the page can do about a site's blocklist.
- **The domain is not yours to pick.** The service hands out `guerrillamailblock.com` and the app cannot change it. The `site` parameter does not switch domains.
- **Mail is deleted after about an hour**, and the address itself can be recycled. It is not a mailbox to keep.
- **Receive only.** There is no way to reply or send from the page.
- **No attachment download.** Attachments show as a count and nothing more.
- **The address you chose is not guaranteed.** If someone already has it, the service appends digits.
- **It depends on a service that is not ours.** If Guerrilla Mail is down or changes its API, the page says it cannot reach the service instead of pretending the inbox is empty. Mail arriving late, or not at all, is possible.
- **Read state is local.** Marking a message read is remembered in this browser, not by the service.

## Files

- `index.html` — the whole app: markup, styles and the API client.
- `README.md` — this file.

Free, no account, no tracking, no upload. Made by [josam999](https://github.com/josam999).
