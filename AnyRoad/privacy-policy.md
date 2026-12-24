# Datenschutzerklärung — AnyRoad

**Stand:** 23. Dezember 2026

AnyRoad ist ein Fahrspiel für iPhone und iPad. Die Spielwelt entsteht aus echten Kartendaten: Straßen, Gebäude und Gelände werden beim Fahren aus dem Internet geladen.

## Verantwortlich
Lasse Westphal
E-Mail: pilzkoma@gmail.com

## 1. Kurz gesagt

- AnyRoad hat **keine Konten**, **kein Tracking**, **keine Werbung** und **keine Analyse-Dienste**. Einen eigenen Server gibt es nur für Kartendaten, ohne Zugriffsauswertung.
- Die App fragt **nicht nach deinem Standort**. Du startest in Berlin und wählst selbst, wo du fährst.
- Dein Spielstand liegt nur auf deinem Gerät und in dessen Backup. Der Anbieter hat darauf keinen Zugriff.
- Für die Spielwelt lädt die App Karten vom Kartenspeicher des Anbieters bei Cloudflare, von OpenFreeMap und von Amazon Web Services. Die Ortssuche und die Auswahlkarte kommen von Apple. Dabei wird technisch bedingt deine IP-Adresse übertragen.

## 2. Was auf deinem Gerät gespeichert wird

- **Spielstand:** Credits, Autos, Tuning, Aussehen und Ergebnisse von Rennen und Driftzonen
- **Einstellungen:** Lenkung, Neigungssteuerung, Haptik, Ton und Lautstärke
- **Offline-Karten:** Name, Mittelpunkt und Größe der Gebiete, die du heruntergeladen hast
- **Karten-Zwischenspeicher:** bereits geladene Kartenstücke, damit sie nicht jedes Mal neu geladen werden. Daraus lässt sich ablesen, welche Gegenden du im Spiel besucht hast.

Spielstand, Einstellungen und die Liste deiner Offline-Karten sind im Backup deines Geräts enthalten, wenn du es eingeschaltet hast. Die Kartendaten selbst werden nicht gesichert.

Für die Neigungssteuerung liest die App den Bewegungssensor. Die Werte werden nur im Moment zum Lenken verwendet und weder gespeichert noch übertragen.

## 3. Verbindungen ins Internet

| Dienst | Anbieter | Wofür | Übermittelt |
|---|---|---|---|
| AnyRoad-Karten auf Cloudflare R2 | Cloudflare, Inc., USA (Speicher des Anbieters der App) | Detailkarten für Deutschland: Straßen mit Spuren und Breiten, Gebäude mit Dachformen, Bäume, Ampeln, Laternen | IP-Adresse, angefragter Kartenausschnitt, allgemeine App-Kennung (User-Agent) |
| OpenFreeMap | Hyperknot Software Kft., Ungarn | Straßen, Gebäude und Flächen außerhalb Deutschlands und für die Navigation | IP-Adresse, angefragter Kartenausschnitt, allgemeine App-Kennung (User-Agent) |
| Terrain Tiles auf Amazon S3 | Amazon Web Services, Inc., USA | Geländehöhen | IP-Adresse, angefragter Kartenausschnitt, allgemeine App-Kennung (User-Agent) |
| Apple Karten | Apple | Ortssuche und Karte zum Auswählen eines Ziels oder Offline-Gebiets | IP-Adresse, dein Suchbegriff, die Gegend, in der du im Spiel gerade fährst, und der angezeigte Kartenausschnitt |

- Der **Kartenausschnitt** ist die Gegend, in der du im Spiel fährst, durch die deine Route führt oder die du herunterlädst. Er ist nicht dein tatsächlicher Standort.
- Namen, Konten oder Geräte-IDs sendet die App nicht. Für den eigenen Kartenspeicher sind keine Zugriffsprotokolle eingeschaltet, und der Anbieter der App wertet die Abrufe nicht aus. Cloudflare verarbeitet die IP-Adresse, um die Daten auszuliefern und Angriffe abzuwehren.
- Bereits geladene Gebiete funktionieren ohne Internet. Dann werden dafür keine Karten abgerufen.

**OpenFreeMap** speichert nach eigenen Angaben in den normalen Zugriffsprotokollen keine IP-Adressen. Fehlerprotokolle können sie enthalten und werden nach 7 Tagen gelöscht. Bei Angriffen kann OpenFreeMap IP-Adressen vorübergehend bis zu 30 Tage speichern. Ausgeliefert werden die Karten über das Netzwerk von Cloudflare.

**Rechtsgrundlage** ist Art. 6 Abs. 1 lit. b DSGVO: Ohne diese Daten kann die App die Spielwelt und die Suche, die du nutzt, nicht bereitstellen.

**Übermittlung in die USA:** Cloudflare ist nach dem EU-US Data Privacy Framework zertifiziert (Art. 45 DSGVO). Die Höhendaten liegen auf Servern von Amazon Web Services in den USA. Die Übermittlung ist nötig, um die von dir gewählte Gegend zu laden (Art. 49 Abs. 1 lit. b DSGVO).

Datenschutzbestimmungen der Anbieter:
- Cloudflare: https://www.cloudflare.com/privacypolicy/
- OpenFreeMap: https://openfreemap.org/privacy/
- Amazon Web Services: https://aws.amazon.com/privacy/
- Apple Karten: https://www.apple.com/legal/privacy/data/de/apple-maps/

## 4. Links zu anderen Seiten

Unter *Karte → Einstellungen* findest du Links zu dieser Erklärung und zur Support-Seite (beide auf GitHub) sowie zu OpenStreetMap, Sketchfab und Creative Commons. Sie öffnen sich im Browser, erst wenn du sie antippst. Dort gelten die Datenschutzbestimmungen der jeweiligen Seite.

## 5. App Store und TestFlight

Die App wird über Apple verteilt. Hast du in iOS der Weitergabe von Analysedaten an App-Entwickler zugestimmt, stellt Apple dem Anbieter Absturzberichte und Nutzungsstatistiken ohne deinen Namen bereit.

Nimmst du über **TestFlight** an einem Test teil, erhält der Anbieter von Apple zusätzlich Absturzberichte, Angaben zu Gerät und Nutzung der Testversion sowie das Feedback, das du selbst sendest. Hast du die Einladung per E-Mail bekommen, gehören auch dein Name und deine E-Mail-Adresse dazu. Der Anbieter nutzt diese Angaben nur, um den Test durchzuführen und Fehler zu beheben (Art. 6 Abs. 1 lit. f DSGVO). Du kannst den Test jederzeit in der TestFlight-App beenden.

Es gilt jeweils die Datenschutzrichtlinie von Apple: https://www.apple.com/legal/privacy/de-ww/

## 6. Speicherdauer und Löschung

- **Offline-Karten** löschst du in der App unter *Karte → Offline-Karten*.
- **Alles andere** wird entfernt, wenn du die App löschst. In einem vorhandenen Geräte-Backup bleibt der Spielstand, bis das Backup überschrieben oder gelöscht wird.
- Für die Dienste aus Abschnitt 3 gelten deren Speicherfristen.

## 7. Deine Rechte

Du hast nach der DSGVO das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch. Dein Spielstand liegt nur bei dir, darüber bestimmst du direkt auf deinem Gerät. Für Fragen schreib an die E-Mail-Adresse oben unter „Verantwortlich“. Du kannst dich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren.

## 8. Änderungen

Ändern sich Funktionen der App, passen wir diese Erklärung an. Es gilt die jeweils aktuelle Fassung in diesem Repository.

---

[English version](privacy-policy-en.md)
