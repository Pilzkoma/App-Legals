# Privacy Policy – BuchWelt

**Last updated:** 31 December 2026

This policy explains which data the **BuchWelt** app ("the app") processes, where it is stored and what your rights are. It covers iPhone and Android. Sections 1 to 6 describe the iPhone app; section 7 explains what is different on Android. The German version is authoritative.

## Controller

Lasse Westphal
Email: pilzkoma@gmail.com

## 1. Summary

- No account, no login, no BuchWelt server.
- Your library is stored on your iPhone and in your private iCloud. The developer has no access to it.
- No tracking, no ads, no analytics tools. The iPhone app contains no third-party SDKs; the Android app uses Google ML Kit for scanning (see section 7).
- To find books, the app queries public book databases (Google Books, German National Library, French National Library, lobid.org, Open Library).
- By default, AI features run with Apple Intelligence on your device. Data only goes to an AI provider if you add your own API key and agree.

## 2. Data the app processes

- **Library:** title, author, ISBN, cover link, description, page count, reading status, current page, rating, genres, language, dates added and finished
- **Wishlist:** title, author, ISBN, cover link, description, page count, language
- **Settings:** reminder interval, preferred book language, selected AI provider, color theme and background picture of the library. If you choose a photo of your own, a downscaled copy stays on this iPhone only.
- **Your own AI key (optional):** stored only in this iPhone's Keychain. It is not synced via iCloud and never sent to the developer.
- **Camera:** the scanner analyses the live image on the device to read barcodes and ISBNs. These images are not stored. A cover photo is only taken when you press the shutter.
- **Your own cover (optional):** if you scan the cover of your copy in the book detail or choose a photo for it, the app stores a downscaled copy with that book. Like the rest of your library it syncs through your private iCloud and is not sent to anyone else. You can remove it there at any time.

The app does **not** process location, contacts, health data or advertising identifiers.

## 3. Storage

- **On your iPhone:** in the app's local database.
- **Your private iCloud (CloudKit):** if you are signed in to iCloud, your library and wishlist sync through your personal, private iCloud database. Only you have access. Apple's privacy policy applies.
- **Reading reminders:** local notifications scheduled by the iPhone. No data is transmitted.

## 4. Network requests and recipients

### 4.1 Book databases
When you scan or type an ISBN, look up or add a book series, photograph a cover, open "Entdecken" (Discover), request AI recommendations for new books, load a book description without AI or when the app fills in missing genres or covers, it queries:

| Service | Provider | Data sent |
|---|---|---|
| Google Books API | Google LLC, USA | ISBN or search term (title, author, genre, text recognised on the cover), language filter |
| Catalogue of the German National Library | Deutsche Nationalbibliothek, Frankfurt am Main and Leipzig, Germany | ISBN, title of the book or series, surname of the author |
| lobid.org | hbz (North Rhine-Westphalian Library Service Centre), Cologne, Germany | ISBN |
| Catalogue of the French National Library | Bibliothèque nationale de France, Paris, France | ISBN, title of the book or series, surname of the author |
| Open Library | Internet Archive, USA | ISBN, title of the book or series |

The German National Library is only asked when you scan or search for a book series. The French National Library is asked for books with a French ISBN and when you search for a series by name. lobid.org and Open Library are asked when the sources before them have no result or lack details such as author or cover, Open Library also for English series and when you search for a series by name. If a new book has no cover, the app looks for one at Google Books and, for a French ISBN, the French National Library. Only if you switch on "Fehlende Cover automatisch suchen" (search missing covers automatically) in Settings, it also asks Open Library and looks for other editions, and then repeats this at most once a week at launch. The switch is off at first.

Your **IP address** and a generic app identifier (user agent, bundle ID) are transmitted for technical reasons. Cover images are loaded directly from these services (mostly `books.google.com`), which also transmits your IP address. No names, accounts or device IDs are sent, and your library is never sent as a whole.

Legal basis:
- Searches you start: Art. 6(1)(b) GDPR.
- Automatic genre and cover enrichment: Art. 6(1)(f) GDPR, for complete book data used in the library, statistics and recommendations.
- Automatic cover search at Open Library: your consent through the switch (Art. 6(1)(a) GDPR). You can withdraw it at any time by switching it off.

Transfers to the USA:
- **Google:** under the EU-US Data Privacy Framework, under which Google is certified.
- **Open Library:** case by case, to carry out the search you requested (Art. 49(1)(b) GDPR), and for the automatic cover search with your consent (Art. 49(1)(a) GDPR). The USA does not offer protection equivalent to EU law for this; US authorities could access transferred data.

### 4.2 Apple Intelligence (default)
Summaries, recommendations, the book chat and cover recognition use Apple Intelligence **on your iPhone** by default. The data does not leave your device. Without Apple Intelligence, only these AI features are unavailable.

### 4.3 Your own AI key (optional)
In Settings you can add your own API key for an AI provider. The app asks for your consent before saving it. After that, AI features send data **directly from your iPhone** to the provider you chose:

- **Recommendations:** titles, authors, ratings and short descriptions of books you have read, your top genres, chosen themes, a book you name for comparison, and your book languages. With "Aus meinem Regal" (From my shelf) also titles, authors and short descriptions of up to twelve unread books in your library
- **Summary:** the book's title, author and blurb
- **Book chat:** title, author and blurb, your messages and the conversation history
- **Cover recognition:** the cover photo, downscaled and without location metadata. It is only sent to providers with image support, and the app asks once before the first upload. Otherwise the text recognised on the cover is sent.

| Provider | Located in |
|---|---|
| Google Gemini | Google LLC, USA |
| OpenAI | OpenAI, USA (EU: OpenAI Ireland Ltd.) |
| Anthropic (Claude) | Anthropic PBC, USA (EU: Anthropic Ireland, Limited) |
| xAI (Grok) | X.AI LLC, USA |
| DeepSeek | Hangzhou DeepSeek Artificial Intelligence Co., Ltd., China |

You hold the contract with the AI provider and use your own key. The developer does not receive this data. The provider's terms and privacy policy apply, including whether inputs are stored or used for training. Providers outside the EU, especially in China, may not offer a level of data protection comparable to the EU.

Legal basis: your consent (Art. 6(1)(a) and Art. 49(1)(a) GDPR). You can withdraw it at any time by removing the key under *Settings → Own AI key → Remove key*. The app then uses on-device Apple Intelligence again.

### 4.4 Apple
If you allowed iOS to share analytics with app developers, Apple provides anonymised crash reports and usage statistics. The app has no influence on this.

The app makes no other network connections and shares no personal data with third parties.

## 5. Permissions

| Permission | Purpose |
|---|---|
| Camera | Scan ISBNs, barcodes and covers |
| Notifications | Reading reminders (optional) |

## 6. Retention and deletion

- **Library and wishlist:** kept until you delete them. You can delete single books in the app or everything under *Settings → Delete all data*, which also removes the data from your iCloud and your other devices.
- **Own AI key:** *Settings → Remove key*.
- **iCloud data:** can also be deleted in iOS Settings under *[Your name] → iCloud → Manage Storage*.
- Deleting the app removes all local data.

## 7. Differences in the Android app

The controller, book databases (4.1), AI providers with your own key (4.3) and camera use are the same. The following is different:

- **Storage:** your library and wishlist are stored only in the app's local database on your device. iCloud is not used and nothing syncs between devices.
- **Google backup:** if backup is switched on in your Android settings, Android backs up the app data to your Google account and restores it when you change devices. The developer has no access to it. AI keys are excluded. Google's privacy policy applies.
- **AI:** there is no on-device AI. AI features only run with your own key and after you agree. The key is stored encrypted on the device, protected by the Android Keystore.
- **Scanner (Google ML Kit):** barcodes, text and language are recognised on the device. Camera images and recognised text are not sent to Google in the process. ML Kit does send technical data to Google: device model and Android version, app name and version, an identifier for the installation, performance data, recognition settings and error codes. Google uses it for diagnostics and usage analytics. Legal basis: Art. 6(1)(f) GDPR, our legitimate interest in a reliable scanner. Details: https://developers.google.com/ml-kit/android-data-disclosure
- **Own covers and background photo:** If you scan a cover yourself or choose a photo, the app stores a reduced copy on your device only. These pictures are left out of the Google cloud backup. When you move directly to a new device, they can be transferred with it.
- **Scanning a cover:** For this the app opens Google's document scanner (ML Kit), which is part of Google Play services. According to Google, the pictures are processed on the device. The first time, Google Play services download the scan module. For technical data, see "Scanner (Google ML Kit)".
- **Reading reminders:** scheduled on the device, no data is transmitted.
- **Google Play:** the app is distributed through Google Play. Depending on your Android settings, Google provides crash reports and usage statistics. Google's privacy policy applies.
- **Deletion:** delete single books or everything in the app. Uninstalling removes the local data. An existing backup can be deleted in your Google account.
- **Permissions:** you can revoke camera and notifications at any time in the Android settings.

## 8. Your rights

Under the GDPR you have the right to:
- access (Art. 15)
- rectification (Art. 16)
- erasure (Art. 17)
- restriction of processing (Art. 18)
- data portability (Art. 20)
- object to processing based on legitimate interests (Art. 21)

You may withdraw consent at any time, with effect for the future (Art. 7(3)). You may also lodge a complaint with a data protection supervisory authority (Art. 77).

## 9. Contact

pilzkoma@gmail.com
