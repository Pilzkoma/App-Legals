# Privacy Policy – BuchWelt

**Last updated:** 1 December 2026

This policy explains which data the **BuchWelt** app ("the app") processes, where it is stored and what your rights are. The German version is authoritative.

## Controller

Lasse Westphal
Email: pilzkoma@gmail.com

## 1. Summary

- No account, no login, no BuchWelt server.
- Your library is stored on your iPhone and in your private iCloud. The developer has no access to it.
- No tracking, no ads, no analytics, no third-party SDKs.
- To find books, the app queries public book databases (Google Books, lobid.org, Open Library).
- By default, AI features run with Apple Intelligence on your device. Data only goes to an AI provider if you add your own API key and agree.

## 2. Data the app processes

- **Library:** title, author, ISBN, cover link, description, page count, reading status, current page, rating, genres, language, dates added and finished
- **Wishlist:** title, author, ISBN, cover link, description, language
- **Settings:** reminder interval, preferred book language, selected AI provider
- **Your own AI key (optional):** stored only in this iPhone's Keychain. It is not synced via iCloud and never sent to the developer.
- **Camera:** the scanner analyses the live image on the device to read barcodes and ISBNs. No photos are stored. A cover photo is only taken when you press the shutter.

The app does **not** process location, contacts, health data or advertising identifiers.

## 3. Storage

- **On your iPhone:** in the app's local database.
- **Your private iCloud (CloudKit):** if you are signed in to iCloud, your library and wishlist sync through your personal, private iCloud database. Only you have access. Apple's privacy policy applies.
- **Reading reminders:** local notifications scheduled by the iPhone. No data is transmitted.

## 4. Network requests and recipients

### 4.1 Book databases
When you scan or type an ISBN, photograph a cover, open "Entdecken" (Discover) or when the app fills in missing genres, it queries:

| Service | Provider | Data sent |
|---|---|---|
| Google Books API | Google LLC, USA | ISBN or search term (title, author, genre), language filter |
| lobid.org | hbz (North Rhine-Westphalian Library Service Centre), Cologne, Germany | ISBN |
| Open Library | Internet Archive, USA | ISBN |

Your **IP address** and a generic app identifier (user agent, bundle ID) are transmitted for technical reasons. Cover images are loaded directly from these services (mostly `books.google.com`), which also transmits your IP address. No names, accounts or device IDs are sent, and your library is never sent as a whole.

Legal basis:
- Searches you start: Art. 6(1)(b) GDPR.
- Automatic genre enrichment: Art. 6(1)(f) GDPR, for complete book data used in statistics and recommendations.

Transfers to the USA:
- **Google:** under the EU-US Data Privacy Framework, under which Google is certified.
- **Open Library:** case by case, to carry out the search you requested (Art. 49(1)(b) GDPR).

### 4.2 Apple Intelligence (default)
Summaries, recommendations, the book chat and cover recognition use Apple Intelligence **on your iPhone** by default. The data does not leave your device. Without Apple Intelligence, only these AI features are unavailable.

### 4.3 Your own AI key (optional)
In Settings you can add your own API key for an AI provider. The app asks for your consent before saving it. After that, AI features send data **directly from your iPhone** to the provider you chose:

- **Recommendations:** titles, authors, ratings and short descriptions of books you have read, your top genres, chosen themes and your book languages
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

## 7. Your rights

Under the GDPR you have the right to:
- access (Art. 15)
- rectification (Art. 16)
- erasure (Art. 17)
- restriction of processing (Art. 18)
- data portability (Art. 20)
- object to processing based on legitimate interests (Art. 21)

You may withdraw consent at any time, with effect for the future (Art. 7(3)). You may also lodge a complaint with a data protection supervisory authority (Art. 77).

## 8. Contact

pilzkoma@gmail.com
