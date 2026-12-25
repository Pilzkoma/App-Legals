# Privacy Policy — SteuerPilot

**Last updated:** December 25, 2026

SteuerPilot for iPhone shows your finances: net worth, transactions, portfolio and receipts, plus an estimated tax refund. You create the data in the companion web app. The iPhone app displays it, changes categories and adds receipts. This policy covers the iPhone app and the account it shares with the web app. The German version is the binding one.

## Controller
Lasse Westphal
Email: pilzkoma@gmail.com

## 1. In short

- You need an account with an **email address and password**.
- Your content is **end-to-end encrypted** before it leaves your device. Neither the developer nor Google can read amounts, transactions, receipts or tax details.
- It is stored with **Google Firebase** in the **EU**.
- There is **no tracking**, **no advertising** and **no analytics service of our own**.
- The app does not access your bank or brokerage account and sends nothing to the tax office.

## 2. What data does the app process?

### 2.1 Account
- your **email address** and a random **user ID**
- a **sign-in key** the app calculates from your password. The iPhone app does not send the password itself.
- the times your account was created and last signed in

### 2.2 Encrypted content
This content is stored on the server only in encrypted form:
- accounts, transactions, categories and learned rules
- securities, trades and prices in your portfolio
- assets and debts
- tax return details such as salary, deductions, marital status and church tax. Church tax may allow conclusions about your religion.
- receipts: image or PDF, title, merchant, amount, date, category and note

The key is protected by your password. The developer does not know it and cannot decrypt your content, even on request.

### 2.3 What stays readable on the server
Some technical details are not encrypted, because syncing needs them:
- the kind of record (for example “receipt” or “month of transactions”)
- the year or month it belongs to and a technical identifier
- the time of the last change
- the number and size of records and files

### 2.4 Technical data
Every connection to Firebase technically transmits your **IP address** and details about your device and the Firebase version to Google.

### 2.5 Only on your iPhone
- an encrypted copy of your data, so the app works offline
- changes that have not been transmitted yet, also encrypted
- your sign-in, in the keychain
- the key to your data, in the keychain, protected by Face ID or Touch ID. It stays on this device.

This storage is strictly necessary for the features you use (Section 25 (2) no. 2 TDDDG).

## 3. Camera, photos, files and Face ID

- **Camera:** the app uses the camera only when you scan a receipt, and only after you have agreed. You can withdraw this at any time in the iOS settings.
- **Photos and files:** you choose a receipt image or PDF yourself in the iOS picker. The app receives only that file and has no access to the rest of your photo library or files.
- **Text recognition:** the app reads product, merchant, amount, date and category from the receipt directly on your iPhone. Nothing is sent to us or anyone else for this. You can change every entry before saving.
- **Face ID and Touch ID:** iOS does the check. The app receives no biometric data.

## 4. Recipients and storage location

**Google Firebase** (Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Ireland) is our processor (Art. 28 GDPR):

- **Cloud Firestore** stores the data in Sections 2.2 and 2.3 in data centres in the EU (location “eur3”).
- **Firebase Authentication** manages sign-in and is a global service. Processing by Google LLC in the **USA** may take place. Google LLC is certified under the **EU-US Data Privacy Framework**. In addition, the EU Commission's Standard Contractual Clauses in the Firebase data processing terms apply.

There are no other recipients. We sell no data.

## 5. App Store and TestFlight

The app is distributed through Apple. If you have agreed in iOS to share analytics with app developers, Apple provides the developer with crash reports and usage statistics without your name.

If you take part in a test through **TestFlight**, the developer also receives crash reports, information about your device and your use of the test version, and any feedback you send. If you were invited by email, this includes your name and email address. The developer uses this information only to run the test and fix bugs (Art. 6(1)(f) GDPR).

Apple's privacy policy applies: https://www.apple.com/legal/privacy/en-ww/

## 6. Legal bases

- **Account, storage and syncing of your data:** Art. 6(1)(b) GDPR (providing the app)
- **Email requests:** Art. 6(1)(b) or (f) GDPR. We use them only to reply to you.

## 7. Retention and deletion

- **Your account and content** are kept until you delete your account. This is not possible in the iPhone app itself. You delete it in the web app under *Einstellungen → Konto löschen* (settings → delete account) or by email.
- **By email:** write from your account's email address to the address above, subject “SteuerPilot – delete account”. We delete the account and its data within 30 days and confirm it.
- **On your iPhone:** tap the lock in *Übersicht* (overview), then *Abmelden* (sign out). This removes the key from the keychain. The encrypted copy is removed when you delete the app. It may remain, encrypted, in a device backup until that backup is deleted.

## 8. Your rights

Under the GDPR you have the right of access, rectification, erasure, restriction of processing, data portability and objection. Write to the email address above. Because your content is encrypted, we can only hand it over in encrypted form. You can read it in the app.

You may also lodge a complaint with a data protection supervisory authority.

## 9. No automated decisions

Your iPhone calculates the estimated refund from your own entries. It is for your orientation only. There is no profiling and no automated decision-making within the meaning of Art. 22 GDPR.

## 10. Changes

If the app's features change, this policy will be updated. The current version in this repository applies.

---

[Deutsche Version](privacy-policy.md)
