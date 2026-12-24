# Privacy Policy — AnyRoad

**Last updated:** December 23, 2026

AnyRoad is a driving game for iPhone and iPad. Its world is built from real map data: roads, buildings and terrain are downloaded from the internet as you drive. The German version is the binding one.

## Controller
Lasse Westphal
Email: pilzkoma@gmail.com

## 1. In short

- AnyRoad has **no accounts**, **no tracking**, **no ads** and **no analytics services**. Its only server of its own stores map data, without analysing access.
- The app does **not ask for your location**. You start in Berlin and choose where to drive.
- Your saved game stays on your device and in its backup. The developer has no access to it.
- To build the world, the app downloads maps from the provider's map storage at Cloudflare, from OpenFreeMap and from Amazon Web Services. Place search and the map picker are provided by Apple. For technical reasons, your IP address is transmitted in the process.

## 2. What is stored on your device

- **Saved game:** credits, cars, tuning, appearance, and results of races and drift zones
- **Settings:** steering, tilt control, haptics, sound and volume
- **Offline maps:** name, center and size of the areas you downloaded
- **Map cache:** pieces of the map that were already loaded, so they don't have to be downloaded every time. They show which areas you have visited in the game.

Your saved game, settings and list of offline maps are included in your device backup if you have it turned on. The map data itself is not backed up.

For tilt control, the app reads the motion sensor. The values are only used for steering at that moment and are neither stored nor transmitted.

## 3. Internet connections

| Service | Provider | Used for | Data transmitted |
|---|---|---|---|
| AnyRoad maps on Cloudflare R2 | Cloudflare, Inc., USA (storage of the app's provider) | Detailed maps of Germany: roads with lanes and widths, buildings with roof shapes, trees, traffic lights, street lamps | IP address, requested map area, general app identifier (user agent) |
| OpenFreeMap | Hyperknot Software Kft., Hungary | Roads, buildings and land areas outside Germany and for navigation | IP address, requested map area, general app identifier (user agent) |
| Terrain Tiles on Amazon S3 | Amazon Web Services, Inc., USA | Terrain elevation | IP address, requested map area, general app identifier (user agent) |
| Apple Maps | Apple | Place search and the map for picking a destination or offline area | IP address, your search term, the area you are currently driving in within the game, and the map area shown |

- The **map area** is the area you drive in within the game, that your route passes through, or that you download. It is not your actual location.
- The app does not send names, accounts or device IDs. Access logs are switched off for the app's own map storage, and the developer does not analyse the requests. Cloudflare processes the IP address to deliver the data and to fend off attacks.
- Areas you have already downloaded work without internet. No maps are requested for them.

**OpenFreeMap** states that its regular access logs contain no IP addresses. Error logs may contain them and are deleted after 7 days. During attacks, OpenFreeMap may temporarily store IP addresses for up to 30 days. The maps are delivered through Cloudflare's network.

**Legal basis** is Art. 6(1)(b) GDPR: without this data, the app cannot provide the game world and the search you use.

**Transfer to the USA:** Cloudflare is certified under the EU-US Data Privacy Framework (Art. 45 GDPR). The elevation data is hosted on Amazon Web Services servers in the USA. The transfer is necessary to load the area you chose (Art. 49(1)(b) GDPR).

Privacy policies of the providers:
- Cloudflare: https://www.cloudflare.com/privacypolicy/
- OpenFreeMap: https://openfreemap.org/privacy/
- Amazon Web Services: https://aws.amazon.com/privacy/
- Apple Maps: https://www.apple.com/legal/privacy/data/en/apple-maps/

## 4. Links to other sites

Under *Karte → Einstellungen* (map → settings) you will find links to this policy and the support page (both on GitHub) as well as to OpenStreetMap, Sketchfab and Creative Commons. They open in your browser only when you tap them. The privacy policy of the respective site applies there.

## 5. App Store and TestFlight

The app is distributed through Apple. If you have agreed in iOS to share analytics with app developers, Apple provides the developer with crash reports and usage statistics without your name.

If you take part in a test through **TestFlight**, the developer also receives crash reports, information about your device and your use of the test version, and any feedback you send. If you were invited by email, this includes your name and email address. The developer uses this information only to run the test and fix bugs (Art. 6(1)(f) GDPR). You can stop testing at any time in the TestFlight app.

Apple's privacy policy applies: https://www.apple.com/legal/privacy/en-ww/

## 6. Retention and deletion

- Delete **offline maps** in the app under *Karte → Offline-Karten* (map → offline maps).
- **Everything else** is removed when you delete the app. In an existing device backup, the saved game remains until the backup is overwritten or deleted.
- The retention periods of the services in section 3 apply to their data.

## 7. Your rights

Under the GDPR you have the right of access, rectification, erasure, restriction of processing, data portability and objection. Your saved game exists only on your side, so you control it directly on your device. For questions, email pilzkoma@gmail.com. You may also lodge a complaint with a data protection supervisory authority.

## 8. Changes

If the app's features change, this policy will be updated. The current version in this repository applies.

---

[Deutsche Version](privacy-policy.md)
