# Datenschutzerklärung – BuchWelt

**Stand:** 31. Dezember 2026

Diese Datenschutzerklärung beschreibt, welche Daten die App **BuchWelt** (im Folgenden „die App“) verarbeitet, wo sie gespeichert werden und welche Rechte du hast. Sie gilt für iPhone und Android. Die Abschnitte 1 bis 6 beschreiben die iPhone-App; was auf Android anders ist, steht in Abschnitt 7.

## Verantwortlich

Lasse Westphal
E-Mail: pilzkoma@gmail.com

## 1. Kurzfassung

- Kein Konto, kein Login, kein BuchWelt-Server.
- Deine Bibliothek liegt auf deinem iPhone und in deiner privaten iCloud. Der Anbieter hat darauf keinen Zugriff.
- Kein Tracking, keine Werbung, keine Analyse-Tools. Die iPhone-App enthält keine Drittanbieter-SDKs, die Android-App nutzt Google ML Kit zum Scannen (siehe Abschnitt 7).
- Um Bücher zu finden, fragt die App öffentliche Buchdatenbanken ab (Google Books, Deutsche Nationalbibliothek, Bibliothèque nationale de France, lobid.org, Open Library).
- KI-Funktionen laufen standardmäßig mit Apple Intelligence auf deinem Gerät. Nur wenn du selbst einen eigenen API-Schlüssel hinterlegst und zustimmst, gehen Daten an den von dir gewählten KI-Anbieter.

## 2. Welche Daten verarbeitet die App?

Die App verarbeitet nur Daten, die du selbst eingibst oder scannst:

- **Bibliothek:** Titel, Autor, ISBN, Cover-Link, Beschreibung, Seitenzahl, Lesestatus, aktuelle Seite, Bewertung, Genres, Sprache, Datum des Hinzufügens und Beendens
- **Wunschliste:** Titel, Autor, ISBN, Cover-Link, Beschreibung, Seitenzahl, Sprache
- **Einstellungen:** Erinnerungs-Intervall, bevorzugte Buchsprache, gewählter KI-Anbieter, Farbthema und Hintergrundbild der Bibliothek. Wählst du dafür ein eigenes Foto, bleibt eine verkleinerte Kopie nur auf diesem iPhone.
- **Eigener KI-Schlüssel (optional):** liegt nur im Schlüsselbund (Keychain) dieses iPhones. Er wird nicht über iCloud synchronisiert und nie an den Anbieter der App übermittelt.
- **Kamerabild:** Der Scanner wertet das Live-Bild auf dem Gerät aus, um Barcodes und ISBN zu erkennen. Diese Bilder werden nicht gespeichert. Ein Cover-Foto entsteht nur, wenn du den Auslöser drückst (siehe 4.2 und 4.3).
- **Eigenes Cover (optional):** Scannst du im Buchdetail das Cover deines Buchs oder wählst ein Foto dafür aus, speichert die App eine verkleinerte Kopie bei diesem Buch. Sie wird wie die übrige Bibliothek über deine private iCloud synchronisiert und an niemanden sonst übertragen. Du kannst sie dort jederzeit entfernen.

Die App verarbeitet **keine Standortdaten**, **keine Kontakte**, **keine Gesundheitsdaten** und **keine Werbe-IDs**.

## 3. Wo werden deine Daten gespeichert?

### 3.1 Lokal auf deinem iPhone
Alle Daten liegen in der lokalen App-Datenbank.

### 3.2 Deine private iCloud (CloudKit)
Bist du in iCloud angemeldet, synchronisiert die App Bibliothek und Wunschliste über deine **persönliche, private iCloud-Datenbank** mit deinen anderen Geräten. Nur du hast Zugriff. Apple stellt die Infrastruktur bereit, der Anbieter der App hat keinen Zugriff. Es gilt die Datenschutzerklärung von Apple.

### 3.3 Lese-Erinnerungen
Erinnerungen sind lokale Mitteilungen, die das iPhone selbst plant. Dafür werden keine Daten übertragen.

## 4. Netzwerk-Aufrufe und Empfänger

### 4.1 Buchdatenbanken
Wenn du ein Buch scannst, eine ISBN eintippst, eine Buchreihe suchst oder hinzufügst, ein Cover fotografierst, „Entdecken“ öffnest, KI-Empfehlungen für neue Bücher holst, ohne KI eine Buchbeschreibung lädst oder die App fehlende Genres oder Cover ergänzt, fragt sie diese Dienste ab:

| Dienst | Anbieter | Übermittelt |
|---|---|---|
| Google Books API | Google LLC, USA | ISBN oder Suchbegriff (Titel, Autor, Genre, auf dem Cover erkannter Text), Sprachfilter |
| Katalog der Deutschen Nationalbibliothek | Deutsche Nationalbibliothek, Frankfurt am Main und Leipzig | ISBN, Titel des Buchs oder der Reihe, Nachname des Autors |
| lobid.org | Hochschulbibliothekszentrum NRW (hbz), Köln | ISBN |
| Katalog der Bibliothèque nationale de France | Bibliothèque nationale de France, Paris | ISBN, Titel des Buchs oder der Reihe, Nachname des Autors |
| Open Library | Internet Archive, USA | ISBN, Titel des Buchs oder der Reihe |

Die Deutsche Nationalbibliothek wird nur gefragt, wenn du eine Buchreihe scannst oder suchst. Die Bibliothèque nationale de France wird bei Büchern mit französischer ISBN gefragt und wenn du eine Reihe nach Namen suchst. lobid.org und Open Library werden gefragt, wenn die Quellen davor kein Ergebnis liefern oder Angaben wie Autor oder Cover fehlen, Open Library außerdem bei englischen Reihen und wenn du eine Reihe nach Namen suchst. Hat ein neues Buch kein Cover, sucht die App bei Google Books und bei französischer ISBN auch bei der Bibliothèque nationale de France danach. Nur wenn du in den Einstellungen „Fehlende Cover automatisch suchen“ einschaltest, sucht sie auch bei Open Library und nach anderen Auflagen, dann außerdem höchstens einmal pro Woche beim Start. Der Schalter ist anfangs aus.

Technisch bedingt werden dabei deine **IP-Adresse** und eine allgemeine App-Kennung (User-Agent, Bundle-ID) übertragen. Cover-Bilder lädt die App direkt von den Servern dieser Dienste (meist `books.google.com`). Auch dabei wird deine IP-Adresse übertragen. Namen, Konten oder Geräte-IDs werden nicht gesendet, und deine Bibliothek wird nie als Ganzes übertragen.

Rechtsgrundlagen:
- Von dir ausgelöste Suchen: Art. 6 Abs. 1 lit. b DSGVO.
- Automatische Ergänzung von Genres und Covern: Art. 6 Abs. 1 lit. f DSGVO. Das berechtigte Interesse liegt in vollständigen Buchdaten für Bibliothek, Statistik und Empfehlungen.
- Automatische Cover-Suche bei Open Library: deine Einwilligung über den Schalter (Art. 6 Abs. 1 lit. a DSGVO). Du kannst sie jederzeit widerrufen, indem du ihn ausschaltest.

Übermittlung in die USA:
- **Google:** gestützt auf das EU-US Data Privacy Framework, unter dem Google zertifiziert ist.
- **Open Library:** im Einzelfall zur Durchführung der von dir angefragten Suche (Art. 49 Abs. 1 lit. b DSGVO), bei der automatischen Cover-Suche mit deiner Einwilligung (Art. 49 Abs. 1 lit. a DSGVO). In den USA besteht dafür kein dem EU-Recht gleichwertiger Schutz; US-Behörden könnten auf übertragene Daten zugreifen.

Datenschutzbestimmungen der Anbieter:
- Google: https://policies.google.com/privacy
- Deutsche Nationalbibliothek: https://www.dnb.de/datenschutz
- Bibliothèque nationale de France: https://www.bnf.fr
- hbz/lobid: https://www.hbz-nrw.de/datenschutz
- Internet Archive: https://archive.org/about/terms.php

### 4.2 Apple Intelligence (Standard)
Zusammenfassungen, Empfehlungen, der Buch-Chat und die Cover-Erkennung nutzen standardmäßig das Sprachmodell von Apple Intelligence **direkt auf deinem iPhone**. Die Daten verlassen dein Gerät dabei nicht. Ist Apple Intelligence nicht verfügbar, fallen nur diese KI-Funktionen weg, alles andere funktioniert weiter.

### 4.3 Eigener KI-Schlüssel (optional)
In den Einstellungen kannst du einen eigenen API-Schlüssel für einen KI-Anbieter hinterlegen. Vor dem Speichern bittet die App um deine Zustimmung. Danach sendet sie für KI-Funktionen Daten **direkt von deinem iPhone** an den von dir gewählten Anbieter:

- **Empfehlungen:** Titel, Autoren, Bewertungen und Kurzbeschreibungen deiner gelesenen Bücher, deine häufigsten Genres, gewählte Themen, ein Buch, das du als Vergleich nennst, und deine Buchsprachen. Bei „Aus meinem Regal“ zusätzlich Titel, Autoren und Kurzbeschreibungen von bis zu zwölf ungelesenen Büchern aus deiner Bibliothek
- **Zusammenfassung:** Titel, Autor und Klappentext des Buchs
- **Buch-Chat:** Titel, Autor und Klappentext, deine Nachrichten und der bisherige Gesprächsverlauf
- **Cover-Erkennung:** das Cover-Foto, verkleinert und ohne Standortdaten (nur bei Anbietern mit Bildverarbeitung; vor der ersten Übertragung fragt die App einmalig), sonst der auf dem Cover erkannte Text

| Anbieter | Sitz |
|---|---|
| Google Gemini | Google LLC, USA |
| OpenAI | OpenAI, USA (in der EU: OpenAI Ireland Ltd.) |
| Anthropic (Claude) | Anthropic PBC, USA (in der EU: Anthropic Ireland, Limited) |
| xAI (Grok) | X.AI LLC, USA |
| DeepSeek | Hangzhou DeepSeek Artificial Intelligence Co., Ltd., China |

Das Vertragsverhältnis mit dem KI-Anbieter schließt du selbst ab, und du nutzt deinen eigenen Schlüssel. Der Anbieter der App erhält diese Daten nicht. Für die Verarbeitung beim KI-Anbieter gelten dessen Bedingungen und Datenschutzbestimmungen. Dort ist auch geregelt, ob Eingaben gespeichert oder zum Training genutzt werden. Bei Anbietern außerhalb der EU, insbesondere in China, besteht unter Umständen kein mit der EU vergleichbares Datenschutzniveau.

Rechtsgrundlage ist deine Einwilligung (Art. 6 Abs. 1 lit. a und Art. 49 Abs. 1 lit. a DSGVO). Du kannst sie jederzeit widerrufen, indem du den Schlüssel unter *Einstellungen → Eigener KI-Schlüssel → Schlüssel entfernen* löschst. Danach nutzt die App wieder Apple Intelligence auf dem Gerät.

### 4.4 Apple
Die App wird über den App Store vertrieben. Hast du in iOS der Weitergabe von Analyse- und Absturzdaten an Entwickler zugestimmt, stellt Apple anonymisierte Absturzberichte und Nutzungsstatistiken bereit. Darauf hat die App keinen Einfluss. Es gilt die Datenschutzerklärung von Apple.

Darüber hinaus stellt die App keine Netzwerkverbindungen her und gibt keine personenbezogenen Daten an Dritte weiter.

## 5. Berechtigungen

| Berechtigung | Wofür |
|---|---|
| Kamera | ISBN, Barcode und Cover scannen |
| Mitteilungen | Lese-Erinnerungen (optional) |

Du kannst beide Berechtigungen jederzeit in den iOS-Einstellungen widerrufen. Ohne Kamera kannst du die ISBN eintippen.

## 6. Speicherdauer und Löschung

- **Bibliothek und Wunschliste** bleiben gespeichert, bis du sie löschst. Das geht für einzelne Bücher in der App oder für alles unter *Einstellungen → Alle Daten löschen*. Dabei werden die Daten auch aus deiner iCloud und damit von deinen anderen Geräten entfernt.
- **Eigener KI-Schlüssel:** *Einstellungen → Schlüssel entfernen*.
- **iCloud-Daten** kannst du zusätzlich in den iOS-Einstellungen unter *[Dein Name] → iCloud → Speicher verwalten* löschen.
- Beim Löschen der App werden alle lokalen Daten entfernt.
- Für Buchdatenbanken und KI-Anbieter gelten deren Speicherfristen.

## 7. Besonderheiten der Android-App

Verantwortlicher, Buchdatenbanken (4.1), KI-Anbieter bei eigenem Schlüssel (4.3) und Kamera-Nutzung sind gleich. Anders ist Folgendes:

- **Speicherort:** Bibliothek und Wunschliste liegen nur in der lokalen App-Datenbank auf deinem Gerät. iCloud wird nicht genutzt, und es gibt keinen Abgleich zwischen Geräten.
- **Google-Backup:** Hast du die Datensicherung in den Android-Einstellungen eingeschaltet, sichert Android die App-Daten in deinem Google-Konto und stellt sie bei einem Gerätewechsel wieder her. Der Anbieter der App hat darauf keinen Zugriff. KI-Schlüssel sind von der Sicherung ausgenommen. Es gilt die Datenschutzerklärung von Google.
- **KI:** Es gibt keine KI auf dem Gerät. KI-Funktionen laufen nur mit deinem eigenen Schlüssel und nach deiner Zustimmung. Der Schlüssel liegt verschlüsselt auf dem Gerät, gesichert durch den Android Keystore.
- **Scanner (Google ML Kit):** Barcode, Text und Sprache werden auf dem Gerät erkannt. Kamerabilder und erkannter Text werden dabei nicht an Google gesendet. ML Kit übermittelt aber technische Daten an Google: Gerätemodell und Android-Version, Name und Version der App, eine Kennung der Installation, Leistungsdaten, Einstellungen der Erkennung und Fehlercodes. Google nutzt sie für Diagnose und Nutzungsanalyse. Rechtsgrundlage ist Art. 6 Abs. 1 lit. f DSGVO; das berechtigte Interesse liegt in einem zuverlässigen Scanner. Weitere Angaben: https://developers.google.com/ml-kit/android-data-disclosure
- **Eigene Cover und Hintergrundfoto:** Scannst du ein Cover selbst oder wählst du ein Foto, speichert die App eine verkleinerte Kopie nur auf deinem Gerät. Diese Bilder sind vom Google-Backup in der Cloud ausgenommen. Beim direkten Umzug auf ein neues Gerät können sie mit übertragen werden.
- **Cover scannen:** Dafür öffnet die App den Dokumentenscanner von Google (ML Kit), der zu den Google-Play-Diensten gehört. Die Bilder werden nach Angaben von Google auf dem Gerät verarbeitet. Beim ersten Mal laden die Google-Play-Dienste das Scan-Modul herunter. Für technische Daten gilt der Punkt „Scanner (Google ML Kit)“.
- **Lese-Erinnerungen:** Sie werden auf dem Gerät geplant, ohne Datenübertragung.
- **Google Play:** Die App wird über Google Play vertrieben. Je nach deinen Android-Einstellungen stellt Google Absturzberichte und Nutzungsstatistiken bereit. Es gilt die Datenschutzerklärung von Google.
- **Löschen:** Einzelne Bücher oder alles löschst du in der App. Beim Deinstallieren werden die lokalen Daten entfernt. Eine vorhandene Sicherung löschst du in deinem Google-Konto.
- **Berechtigungen:** Kamera und Benachrichtigungen kannst du jederzeit in den Android-Einstellungen widerrufen.

## 8. Deine Rechte

Nach der DSGVO hast du das Recht auf:
- Auskunft (Art. 15)
- Berichtigung (Art. 16)
- Löschung (Art. 17)
- Einschränkung der Verarbeitung (Art. 18)
- Datenübertragbarkeit (Art. 20)
- Widerspruch gegen Verarbeitungen auf Grundlage berechtigter Interessen (Art. 21)

Eine Einwilligung kannst du jederzeit mit Wirkung für die Zukunft widerrufen (Art. 7 Abs. 3 DSGVO). Da deine Bibliothek nur auf deinen Geräten und in deiner eigenen iCloud oder deinem Google-Backup liegt, kannst du die meisten dieser Rechte direkt in der App ausüben. Für alles andere genügt eine E-Mail.

Du kannst dich außerdem bei einer **Datenschutz-Aufsichtsbehörde** beschweren (Art. 77 DSGVO), etwa bei der Behörde deines Wohnorts.

## 9. Keine automatisierten Entscheidungen

Buchempfehlungen sind unverbindliche Vorschläge. Eine automatisierte Entscheidung im Sinne von Art. 22 DSGVO findet nicht statt.

## 10. Änderungen

Ändern sich Funktionen oder Datenflüsse der App, wird diese Erklärung angepasst. Die aktuelle Version ist in der App unter *Einstellungen → Über BuchWelt → Datenschutzerklärung* verlinkt.

## 11. Kontakt

pilzkoma@gmail.com

---

[English version](privacy-policy-en.md)
