# BubbleScan Privacy Policy

**Effective date:** January 2, 2027

BubbleScan is a free Chrome extension that translates the text in manga, manhwa and webtoon images into the language you choose. This policy explains what data the extension and the BubbleScan server process, and why.

**Developer:** Asxeyt Telos · **Contact:** AsxeytTelos@gmail.com

## Summary

- BubbleScan is currently **free**, with a daily limit that protects the service from abuse. No payments are taken and no payment details are requested.
- Translation requires a free BubbleScan account. The account uses only your **email address**. You sign in with your Google account, or with your email and a password you choose.
- Images you choose to translate are processed to produce the translation. **We do not store your images** and do not log the pages you read.
- There is **no** analytics, advertising or tracking, and we **never sell** your data.
- You can delete your account at any time in Settings.

## 1. Account data

Our server stores only the following:

| Data | Why | How long |
| --- | --- | --- |
| Email address | To identify your account and send verification codes | Until you delete your account |
| Hashed password (only if you set one) | To let you sign in with email and password | Until you change it or delete your account |
| Hashed verification codes | To confirm your email when you create an account or set a password | Up to 1 day |
| Hashed session token | To keep you signed in | Up to 90 days, or until you sign out |
| Daily and monthly translation counts | To apply the usage limits and keep the service running smoothly | 13 months |
| IP address at sign-up | To prevent abuse through fake accounts | 30 days |
| Hashed device ID (a random ID the extension creates when installed) and hashed IP address, with a daily count | To share the free daily limit between accounts on the same device or connection, so it can't be bypassed with extra accounts | Up to 2 days |
| Problem reports you submit (section 3) | To fix bugs | 180 days |

## 2. Images and translation

When you start translation on a page, the extension reads the comic images on that page. When you use the "Select area" tool, it captures a screenshot of only the area you select. Images are resized, compressed and sent over an encrypted connection to the BubbleScan server, which uses an AI translation service to read and translate the text.

- **The image is not stored.** To answer faster when the same image is requested again, the server keeps only a fingerprint (hash) of the image, the original text found in it, the translation and the text position, for **60 days**. This record is not linked to any user: we do not record who translated which image.
- Your email address and account details are **not** shared with the translation service. It receives only the image and the translation instruction, and may retain that content under its own terms, including to improve its services. Please do not translate images that contain personal or confidential information.

The extension does not read any page until you click the extension icon in that tab, or turn on "Run automatically on this site" for that site.

## 3. Page addresses and problem reports

Some image servers only serve images to requests that come from their own site. When downloading an image, the extension therefore sends the page's domain (for example `https://www.example.com/`) as a "Referer" header, **only to that image's server**. Page addresses are not sent to the BubbleScan server during translation and are not stored.

**Reporting a problem:** When you submit the "Report a problem" form, the page address shown in the form (which you can see and edit), the problem type, your description, the extension version and the target language are sent to our server. If you are signed in, the report is linked to your account. A copy, including your account email if you are signed in, is emailed to the developer so we can fix the problem and reply. Reports, including the emailed copies, are deleted after **180 days**.

## 4. Sign in with Google (optional)

If you choose "Sign in with Google", Google's own account window opens. We receive only your email address and whether it is verified. We do not request access to any other data in your Google account.

## 5. Data stored in your browser

The following is kept only in your browser's local storage (`chrome.storage.local`) and is not synced to other devices:

- Your session token, stored so that web pages cannot read it
- A random device ID, used only to count the free daily limit (section 1)
- Your settings: target language, extension language, theme, colors and appearance
- The translation cache (text only, no images)
- Whether the on-page panel is minimized
- Sites you chose for automatic translation

## 6. Sharing

We do not sell, rent or trade your data, and we do not share it for advertising. Data is processed only by the service providers we use to run BubbleScan (server hosting, email delivery and translation processing), only to provide the service, and these providers may process it in other countries. We may disclose data if required by law.

## 7. Permissions

| Permission | Why |
| --- | --- |
| `activeTab` | Work only in the tab where you click the extension icon, and capture the screenshot for "Select area" |
| `scripting` | Add the translation layer to the page you choose |
| `storage` | Save your settings, session and translation cache locally |
| `declarativeNetRequestWithHostAccess` | Send the page's domain as "Referer" to the image server (section 3) |
| `identity` | Open the optional "Sign in with Google" window (section 4) |
| Optional site access | Read images only on sites you approve |

## 8. Your rights and deleting your data

- **Delete your account:** Settings → "Delete my account" permanently deletes your account, password, usage history and sessions.
- **Other requests:** To request access to, correction of or deletion of your data, or to object to its processing, email AsxeytTelos@gmail.com. We reply within 30 days.
- **Local data:** Settings → "Clear translation cache" removes the local cache. Uninstalling the extension removes all local data.

## 9. Chrome Web Store User Data Policy

BubbleScan's use of information complies with the Chrome Web Store User Data Policy, including the Limited Use requirements. Data is used only for the extension's single purpose, translating comic images, and for the account service it needs. It is not sold, not used for advertising and not transferred for purposes such as credit assessment.

## 10. Security

All connections to the server use HTTPS. Passwords, verification codes and session tokens are stored in our database only as hashes, never in readable form. No secret keys are included in the extension.

## 11. Children

BubbleScan is not intended for children under 13, and we do not knowingly collect their data. If you believe a child has created an account, contact us and we will delete it.

## 12. Changes

If we add a paid plan, advertising or a new type of data processing, this policy will be updated **before** the change takes effect and published here with a new effective date. Significant changes will also be sent to your account email.
