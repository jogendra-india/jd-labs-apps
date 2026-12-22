---
title: LedgerBal privacy policy
permalink: /ledgerbal/privacy/
---

# LedgerBal privacy policy

LedgerBal is the phone app for LedgerBal (ledgerbal.com), practice software for CA and tax offices.
It shows and changes your firm's data on the LedgerBal server, so it needs a LedgerBal account
that your firm gives you.

| | |
|---|---|
| Developer | **JD Labs India** (Jogendra Dhaka), India |
| Contact | **jogiitr@gmail.com** |
| Last updated | 22 December 2026 |

## What the app sends to the LedgerBal server

Everything goes over an encrypted connection (HTTPS) to ledgerbal.com, and only to do what you asked:

- **Sign-in:** your email address and password, to sign you in. The password is not kept on the phone.
- **Your firm's work:** tasks, comments, status changes, clients and their details (for example
  name, phone, email, PAN, GSTIN, Aadhaar), compliance returns, receipts and dues that you view,
  add or change in the app.
- **Files and photos you choose:** documents you attach to a task or client, and photos of papers
  you scan so the server can read PAN, GSTIN and similar details for you to check.
- **Attendance location:** only when you tap **Check in** or **Check out**, the app reads your
  location once and sends it with the check-in, so your firm can see you were at the office.
  There is no background location and no tracking between check-ins.
- **Text you give the assistant:** what you type or say to create a task with AI or to ask a
  question about your data. Spoken words are turned into text by your phone's own speech service
  before they reach LedgerBal.
- **Push notifications:** if your firm uses them, a notification token for this phone, so the
  server can tell you about a new task.

Your firm (the LedgerBal account owner) controls this data and who in the firm can see it.
LedgerBal does not sell it, show ads, or use it for advertising.

## Services that help

- The LedgerBal server may pass text or a scanned paper to an AI service provider to draft a task,
  read a document or answer a question. Only what is needed for that one request is sent. AI
  results are always shown to you first; nothing is saved until you press Save.
- Push notifications go through Google Firebase Cloud Messaging.
- Speech-to-text and read-aloud use the speech services already on your phone.

## What stays on the phone

- Your sign-in tokens, stored encrypted with a key in the phone's secure hardware (Android Keystore).
- Settings such as language, theme and app lock, and changes waiting to be sent while you are offline.
- Fingerprint or face unlock is done by Android itself. The app never sees or stores your fingerprint or face.

The app turns off Android backup, so none of this is copied to a cloud backup. Documents are hidden
from screenshots and screen recording while they are open.

## Permissions

| Permission | Why |
|---|---|
| Internet | To talk to the LedgerBal server |
| Location (approximate and precise) | Read once at check-in or check-out; asked the first time you check in |
| Notifications | To show new-task and reminder notifications |

Camera photos and files are picked through Android's own camera and file pickers, only when you choose to add one.

## Keeping and deleting data

Your firm's data stays on the LedgerBal server for as long as your firm keeps its account. Signing
out removes your sign-in and waiting changes from the phone. To have your account or data deleted,
ask your firm's LedgerBal administrator or write to **jogiitr@gmail.com**.

## Children

LedgerBal is a work app for professionals and is not meant for children.

## Changes

If this policy changes, the new version is posted on this page with a new date.
