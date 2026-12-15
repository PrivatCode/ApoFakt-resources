# Verpflichtende Version

# Version 5.5.0.0 und ConnectX 2.2.0.0 (öff. 29.09.2026)

## Hotfix 5.5.0.3 und ConnectX 2.2.4.0 (öff. am 14.12.2026)

### eRezept / eVerordnungen

- [x] __#3355__ - Einrichtung fehlender führender Nullen bei der PZN auf dem rosa Rezept/Dispensierung.
- [x] __#3356__ - Deaktivierung der Checkbox von RED-Verordnungsmodul beim Taxieren eines E-Rezeptes, das bereits vorhanden ist, in Neues Rezept/eVerordnungen.
- [x] __#3476__ - Einrichtung eines neuen Reiters 'Verlauf' in den eVerordnungen.
- [x] __#3522__ - Entfernung des Hinweises: 'ein elektronisches Rezept gefunden' in Neues Rezept/eVerordnungen.
- [x] __#3536__ - Farbige Markierung von ASV-Kennzeichen/ASV-Teamnummer sowie ASV-Fachgruppennummer auf dem rosa Rezept und Einrichtung eines neuen Filters für ASV-E-Rezepte (VertragsKNZ=1) in den eVerordnungen.
- [x] __#3540__ - Prüfung des Abgabedatums vor 01.01.2000 und der Rezepturanzahl auf dem AMG-Rezept im Bereich E-Rezept in Neues Rezept/Zyto-Schnittstelle.
- [x] __#3553__ - Einrichtung einer neuen Spalte 'Fehlermeldung' in den Ausstehenden Rezeptabrufen.

### ApoFAKT

- [x] __#3190__ - Eingabe der PZN-Substitutionen mit Zeitfenstern.
- [x] __#3384__ - Einrichtung eines neuen Buttons (eines roten Kreuzchens) zum Löschen einer Organisationseinheit in Neues Rezept.
- [x] __#3417__ - Eingabe der Formel-Variablen mit den Zeitfenstern in Bezug auf neue Arbeitspreise.
- [x] __#3446__ - Verhinderung des Löschens/Hinzufügens von Zusatzattributen ab Status 'WARTET AUF ÜBERTRAGUNG' in Neues Rezept.
- [x] __#3517__ - Korrektur des Schreibfehlers: "Taxierungsformel" & "Zuzahlungsformel" in den Musterrezepturen.
- [x] __#3538__ - Sperrung der Übertragung von FAM aus den eigenen Artikelstammdaten als SOKs über RED-Schnittstelle in Neues Rezept.
- [x] __#3558__ - Export der MG-Preisliste aus dem externen Artikelstamm. 
- [x] __#3564__ - Kennzeichnung der Verwürfe als Icon in Neues Rezept - Reiter Verlauf. 
- [x] __#3571__ - Korrektur bei der aufgepoppten Warnung über Abweichungen bei der Substitution in Neues Rezept. 
- [x] __#3579__ - Entfernung fehlerhafter Logdatei im Verlauf nach dem Storno und dem Löschen der Verknüpfung eines E-Rezeptes (RED-Schnittstelle) in Neues Rezept.
- [x] __#3582__ - Einrichtung einer neuen Spalte 'Ausstellungsdatum' in Neues Rezept. 
- [x] __#3588__ - Korrektur der Berechnung des Preisvergleich Arbeitspreises.

Hinweis: Bei dem Update auf ApoFAKT-Version 5.5.0.3 bitte passende ConnectX-Version 2.2.4.0 installieren.

## Hotfix 5.5.0.2 und ConnectX 2.2.2.0 (öff. am 25.11.2026)

### eRezept / eVerordnungen

- [x] __#3225__ - Anzeige des Verlaufs von Rezeptanforderungen per KIM in der Taxierungsübersicht.
- [x] __#3493__ - Sperrung der Checkbox 'an RED-Verordnungsmodul übertragen' bei den PKV-Rezepten in Neues Rezept.
- [x] __#3495__ - Zeilenumbruch und Verkleinerung der Schriftgröße im Feld 'Krankenkasse bzw. Kostenträger' in den eVerordnungen: Rosa Rezept.
- [x] __#3498__ - Schnellsteuerung der Organisationseinheiten über eine Funktionstaste (F-Taste) in Neues Rezept.
- [x] __#3510__ - Entfernung der Korrektursperre für E-Rezepte.

### ApoFAKT

- [x] __#3300__ - Darstellung des Rohertrages = 0,00 EUR bei den FAM-Rezepten in Neues Rezept.
- [x] __#3331__ - Prüfung des Herstellungszeitpunktes wegen einem vom System nicht unterstützten Datum.
- [x] __#3431__ - Import einer Formel aus einer JSON-Datei in den Artikelstammdaten.
- [x] __#3504__ - Sortierung der Spalten im externen Artikelstamm.
- [x] __#3513__ - Ergänzung der Liste 'RZ-gemeldete' um alle GV-gesetzten Artikel bei dem Export für die Abrechnung im externen Artikelstamm.
- [x] __#3514__ - Layoutsänderung: Checkbox 'an RED-Verordnungsmodul übertragen' in Neues Rezept.
- [x] __#3520__ - Besonderheiten bei den PatientenID speichern lassen (Zählerüberlauf in den Feldern: 'ID', 'PatientenID' in den externen Patienten).
- [x] __#3530__ - Entfernung der Ansicht 'v_disp_APO' im Preisänderungsdienst.

### Zyto-Schnittstelle

- [x] __#3499__ - Anpassung des Eingabefokus 'auf das Feld 'Referenznummer' und Nummerierung der ZYTO-Übersicht.
- [x] __#3511__ - Übernahme von Mandanten-ID nach der Aufteilung der Zubereitung.
- [x] __#3515__ - Anzeige und Wiederherstellung stornierter Zubereitungen.

### ConnectX

- [x] __#3496__ - Korrektur des Fehlers beim Aktualisieren der Artikelstammdaten in der Konfiguration mit separaten WWS-Datenabanken im CnX-Preisänderungsdienst.

Hinweis: Bei dem Update auf ApoFAKT-Version 5.5.0.2 bitte passende ConnectX-Version 2.2.2.0 installieren.

## Hotfix 5.5.0.1 und ConnectX 2.2.1.0 (öff. am 22.10.2026)

### eRezept / eVerordnungen

- [x] __#3381__ - Korrektur der Fehlermeldung beim Korrekturvorgang des vom RED-Verordnungsmodul angeforderten E-Rezeptes (nur wenn Anforderungstoken von RED noch nicht vorhanden) in Neues Rezept.

### ApoFAKT

- [x] __#3481__ - Entfernung eines ungültigen Artefaktes (invalid) auf den Zuzahlungsrechnungen.
- [x] __#3484__ - Abkürzung der Spaltennamen: 'Wertänderungsdatum' und 'Neuer Wert' in den Formel-Variablen.

### Statistik und Auswertungen

- [x] __#3466__ - Einrichtung von fehlenden Avoxa-Artikelinformationen bei den neuen Artikeln (Rezepturen) in den Benutzeransichten.

### ConnectX

- [x] __#3474__ - Einmalige Ausgabe der Meldung 'PÄD ... wurde eingespielt' in der Ereignisanzeige.

Hinweis: Bei dem Update auf ApoFAKT-Version 5.5.0.1 bitte passende ConnectX-Version 2.2.1.0 installieren.

## Version 5.5.0

### eRezept / eVerordnungen

- [x] __#2992__ - Optimierung der Maske 'Optionen' in den eVerordnungen.
- [x] __#3015__ - Sperre der Änderung des Abrechnungstyps von PKV auf GKV in den eVerordnungen.
- [x] __#3191__ - Automatisches Setzen der Checkbox 'an RED-Verordnungsmodul übertragen' bei Auswahl der Organisationseinheiten in Neues Rezept.
- [x] __#3137__ - Validierung der LANR der Ärzte in der Liste der Organisationseinheiten.
- [x] __#3151__ - Hinzufügen von 4 fehlenden Zusatzattributen für FAM-eRezepte.
- [x] __#3178__ - Sperre der Übermittlung einer neuen VorgangsID nach einem Korrekturvorgang über die RED-Schnittstelle in Neues Rezept.
- [x] __#3185__ - Entfernung der Meldung 'Ein elektronisches Rezept gefunden' in Neues Rezept/Korrektur.
- [x] __#3242__ - Korrektur des Schreibfehlers in der Menüleiste von ApoFAKT Online bei 'Signatur' (inkl. Stapelsignatur) in den eVerordnungen.
- [x] __#3251__ - Validierung des E-Rezeptes vor dem Versand an das RED-Verordnungsmodul in Bezug auf den Rezepturnamen in Neues Rezept.
- [x] __#3296__ - Aufheben der Verknüpfung beim Storno eines eRezeptes.

### ApoFAKT

- [x] __#2571__ - Einrichtung einer Warnmeldung und Protokollierung bei veralteter AVOXA-Datenbank beim Taxieren im Verlauf in Neues Rezept.
- [x] __#2594__ - Deaktivierung von SSH-Verbindungen ab dem 01.09.2026 (Datenabholung und Scheduler).
- [x] __#3039__ - Keine Berechnung des Vergleichspreises bei negativen Werten von PKV-Rezepten (Rezepturen) in Neues Rezept.
- [x] __#3041__ - Einrichtung einer globalen Option 'PZN-Subst. Bei PKV deaktivieren' im Reiter Taxierung unter den Optionen.
- [x] __#3044__ - Anzeige eines Kommentar-Icons in Neues Rezept, wenn ein Kommentar hinterlegt wurde.
- [x] __#3049__ - Einrichtung eines QR-Codes auf den Zuzahlungsrechnungen über den neuen Parameter unter Optionen - Taxierung - Zuzahlungsrechnung: 'QR-Code drucken'.
- [x] __#3060__ - Korrekte Anzeige der PLZ mit führenden Nullen in der Übersicht taxierter Rezepte und auf den Zuzahlungsrechnungen.
- [x] __#3089__ - Einrichtung der standardmäßigen Option 'Zuzahlung pro Zeile' bei Auseinzelungen in den Rezepturen in Neues Rezept.
- [x] __#3127__ - Entfernung des zweiten 'gebührenfrei'-Kästchens (Korrektur der Zuzahlungsberechnung bei gebührenfreier Taxierung).
- [x] __#3111__ - Prüfung und Korrekturmöglichkeit der BSNR in ApoFAKT.
- [x] __#3135__ - Einrichtung einer Warnmeldung bei fehlender Fallnummer des Patienten im Abgabe-Scanner.
- [x] __#3168__ - Korrektur der Berechnung von EEK Brutto/EEK Netto in den eigenen Artikelstammdaten.
- [x] __#3187__ - Keine Übernahme der Rezept-Sonderstatus 6, 7, 8 und 9 in Neues Rezept.
- [x] __#3183__ - NIS-2: Anpassung der Datenverschlüsselung.
- [x] __#3219__ - Aktivierung des Buttons 'Ersetzen' in Neues Rezept - Neue Verordnung.
- [x] __#3220__ - Auswertung des Impfstoffrabatts bei Auseinzelungen in den Benutzeransichten.
- [x] __#3226__ - Entfernung des Reiters 'Preismoratorium von 01.08.2010 bis 31.12.2011' im ext. Artikelstamm.
- [x] __#3243__ - Einrichtung und Validierung des Versichertenstatus mit den neuen DMP-Stati in Neues Rezept.
- [x] __#3256__ - Korrektur des Schreibfehlers beim Import von Organisationseinheiten in der Taxierung.
- [x] __#3269__ - Anpassung des Apothekenfixums ab 01.07.2026 und 01.01.2027 in den Taxierungsvariablen.
- [x] __#3270__ - Anpassung des Textes im Preiskennzeichen: 70 Zuschlag nach der Arzneimittelpreisvereinbarung §5 Abs. 1 Nr. 3 (Festzuschlag).
- [x] __#3333__ - Korrektur der Zuzahlungsberechnung bei Auseinzelungen mit substituierten PZNs.
- [x] __#3335__ - Korrektur der Variable 'Faktor' in der Zuzahlungsformel bei der Option 'Zuzahlung pro Zeile'.
- [x] __#3375__ - Neues Rezept: Einrichtung neuer Zuzahlungen mit Geltung ab dem 01.01.2027.
- [x] __#3414__ - Korrektur der Übernahme des Hilfsmittelkennzeichens bei betroffenen SOKs im Rezeptausdruck in Neues Rezept.
 
### Privatabrechnung und GKV Zuzahlung

- [x] __#3119__ - Korrektur des Tippfehlers im Feld 'Mahnstopp'.
- [x] __#3124__ - Einrichtung des systemeigenen Mindestdatums in den Rechnungen.
- [x] __#3234__ - Angabe des Abrechnungsmonats bei Zahlungseingängen im Excel-Export der Buchungsliste.

### Zyto-Schnittstelle

- [x] __#3043__ - Automatische Chargenübernahme bei Verwürfen über die ZYTO-Schnittstelle.
- [x] __#3132__ - Neue Darstellung von Therapiedaten/Rezepturnamen in Bezug auf ad/in auf dem Rezept (Zenzy).
- [x] __#3152__ - Korrektur der Fehlermeldung nach dem Löschen der ArztID bei der Bearbeitung von Herstellungsdaten.
- [x] __#3163__ - Korrektur in der Maske 'Charge und Verfallsdatum': fehlende Artikelnamen und doppelte PZNs.

### ConnectX

- [x] __#3099__ - Entfernung des Eintrags 'WWS_Artikelstamm.dbo.ABDA_Excecution-5-0' im CnX-Preisänderungsdienst.
- [x] __#3192__ - Optimierung der Freischaltung des Programms nach Installation des neuen Setups.
- [x] __#3228__ - Verwaltung der Kennwortänderung in ConnectX - REST-API.
- [x] __#3233__ - Überprüfung von Admin- und Grundrechten beim Einspielen des Preisänderungsdienstes.
- [x] __#3244__ - Durchführung interner SQL-Skript-Tests für den alternativen Preisänderungsdienst.
- [x] __#3249__ - Entwicklung eines neuen Tools zur automatischen Generierung des Preisänderungsdienstes.
- [x] __#3254__ - Einrichtung einer neuen Logdatei 'Preisänderungsdienst [TTMMJJJJ] wurde eingespielt.' im CnX-Scheduler und in der Ereignisanzeige.
- [x] __#3320__ - Deaktivierung des Datenabrufs von Rezeptdaten auf Arbeitsplätzen, an denen die Rezeptabrechnung (Taxierung) erfolgt.
- [x] __#3386__ - Keine Verwendung des Feldes 'eRezeptID' beim Stornieren und bei Statusabfragen.

Hinweis: Bei dem Update auf ApoFAKT-Version 5.5.0.0 bitte passende ConnectX-Version 2.2.0.0 installieren.

---

# Version 5.4.9.0 und ConnectX 2.1.8.0 (öff. am 16.06.2026)

## Hotfix 5.4.9.3 (öff. am 27.08.2026)

### ApoFAKT
- [x] __#3363__ - Korrektur der Validierung von Vertriebs- Verkehrsstatus, wenn keine AVOXA-Datenbank vorhanden ist.

## Hotfix 5.4.9.2

### E-Rezept / E-Verordnungen
- [x] __#3150__ - Entfernung der LANR in der Zyto-Schnittstelle bei der Taxierung (RED-E-Rezepte).
- [x] __#3153__ - Korrektur der Fehlermeldung "ungültige Suchkriterien" bei den farbigen Markierungen in den eVerordnungen über Zyto-Schnittstelle.

### ApoFAKT
- [x] __#3157__ - Ergänzung des Verlaufs/der Beschreibung bei den RED-E-Rezepten um Logdateien in Neues Rezept.

## Hotfix 5.4.9.1

### E-Rezept / E-Verordnungen
- [x] __#3133__ - Übernahme von Chargendaten über Abgabescanner nach Auswahl eines eRezeptID in der Zyto-Schnittstelle.

## Version 5.4.9.0

### E-Rezept / E-Verordnungen
- [x] __#2849__ - Hinzufügen des Zusatzattributs 15 bei der Rezeptanforderung, wenn mehrere PZNs taxiert werden.
- [x] __#2861__ - Wechsel von Neues Rezept zum Modul eVerordnungen über den Link 'RezeptID'.
- [x] __#2868__ - Sperre des Stornos der Taxierung nach Status 'WARTET AUF ÜBERTRAGUNG' in Neues Rezept.
- [x] __#2924__ - Einrichtung des Hinweises zur Dokumentationspflicht bei der Dispensierung verifikationspflichtiger Arzneimittel beim Taxieren in den eVerordnungen.
- [x] __#2954__ - Hinzufügen des fehlenden Zusatzattributes 15 bei der zweiten Abrechnungszeile über den Button 'F5 Freigabe, wenn mehrere PZNs taxiert werden.
- [x] __#2968__ - Ergänzung der Artikelangaben um den Hersteller in der Maske 'Charge und Verfallsdatum'.
- [x] __#3031__ - Organisationseinheiten incl. Arztdaten bei dem Import aus der RED-Schnittstelle.
- [x] __#3033__ - Kennzeichnung des E-Rezeptes  in den eVerordnungen, das von dem Zahnarzt ausgestellt wurde.
- [x] __#3034__ - Ersetzung der Spalte 'Anforderung' in Neues Rezept durch einen neuen Filter 'Status': ALLE/nicht gesendete/gesendete ohne Antwort in den Rezeptanforderungen.
- [x] __#3056__ - Berechnung der Prüfziffer der Versicherten-ID in der RED-Schnittstelle.

### ApoFAKT
- [x] __#2772__ - Einrichtung des Hinweises auf Nichtabrechenbarkeit von Klinikpackungen (FAM, Rezepturen) in Neues Rezept.
- [x] __#2828__ - Übernahme der E-RezeptID ins Rosa Rezept zur besseren Übersicht in Rezept suchen.
- [x] __#2831__ - Korrektur des Doppelklicks auf den Link über NES-Status in Neues Rezept.
- [x] __#2844__ - Darstellung des Verkehrsstatus/ der Klinikpackung in Musterrezepturen.
- [x] __#2881__ - Programmierung von Dymo-Etikettendrucker LabelWriter 550.
- [x] __#2899__ - Unterschiedliche Kennzeichnung von Vertriebs- Verkehrsstatus im ext. Artikelstamm.
- [x] __#2921__ - Protokollierung von Logdateien Eintrag beim Aufruf von REST-API (Event Type = 11) in der Ereignisanzeige.
- [x] __#2955__ - Korrektur der Zuzahlungsberechnung bei gebührenfreier Taxierung - Spalte 'Zuzahlung' synchronisiert mit dem Kästchen 'Geb.frei'.
- [x] __#2970__ - Korrektur der Fehlermeldung in dem AMG Rabattinfo.
- [x] __#2979__ - Erweiterung des Five-RX-Exportes um Auswahl der CSV-Version V0108 oder V0110.
- [x] __#3002__ - Einrichtung einer Meldung, wenn es zu einem Referenzartikel Biosimilars gibt.
- [x] __#3048__ - Entfernung des Moduls Dauerverordnungen aus Rosa Rezept.
- [x] __#3061__ - Erweiterung der Zuzahlungsrechnungen um das neue Feld 'HL7-Patienten-ID'.

### Privatabrechnung und GKV Zuzahlung
- [x] __#3058__ - Einrichtung von zwei neuen Feldern in der Privatabrechnung:'Korrektur von Rechnung' und 'Korrigiert mit Rechnung'

### Statistik und Auswertungen
- [x] __#2918__ - Optimierungen in den Auswertungen - Kassenabsetzungen.
- [x] __#2982__ - Auswertung fehlender Rezepturdaten (Faktor, Rabatte, etc.) bei dem E-Rezept in Benutzeransichten/Datenabruf.
- [x] __#3085__ - Einrichtung des Filters Einspruchsfrist (von-bis) und weitere Anpassungen in den Kassenabsetzungen.

### ConnectX
- [x] __#2853__ - Einrichtung einer neuen Option zur Umschaltung des Servers zwischen Test- und Produktionsumgebung bei dem Preisänderungsdienst: 'Alternative Datenquelle für PÄD'.
- [x] __#2872__ - Erweiterung des Versands von Bestätigungen durch TCP, neuer On-Demand-Modus in der HL7-Schnttstelle.
- [x] __#2873__ - Verarbeitung der Zusammenführung von Patientendaten (Events) beim Import in der HL7-Schnittstelle.
- [x] __#2874__ - Unterstützung von zwei ADT-Schnittstellen, die Patientendaten aus zwei unterschiedlichen Quellen importieren in der HL7-Schnittstelle.
- [x] __#2875__ - Import zusätzlicher ABDA-Daten in den lokalen Arbeitsspeicher (Cache).
- [x] __#2878__ - Erweiterung der REST-Schnittstellen-Endpunkte zum Abrufen von Daten vom Testserver bei dem Preisänderungsdienst.
- [x] __#2879__ - Einrichtung der Funktion zur Anzeige der BLOB-Felder im Viewer in ConnectX.
- [x] __#2922__ - Verwaltung der Option 'ConnectX Datenimportschnittstelle verwenden' und Protokollierung des Löschens von Aufgaben in der Ereignisanzeige.
- [x] __#2923__ - Einrichtung neuer Radiobuttons 'Pfad auf dem Firebird-Server' und 'Pfad auf dem CnX-Server' im Scheduler - Datensicherung.
- [x] __#2963__ - Aktualisierung des Cache von ABDA nach dem Einspielen eines neuen Preisänderungsdienstes.
- [x] __#2995__ - Einrichtung des zweiten Datenstroms aus KIS-System in der HL7-Schnittstelle.
- [x] __#3073__ - Einrichtung des Ereignisprotokolls bei dem Preisänderungsdienst in den CnX-Diensten.
- [x] __#3086__ - Erweiterung der Logdateien um den Hostnamen 'ConnectX gestartet (RECHNERNAME)'in ConnectX und in der Ereignisanzeige.

Hinweis: Bei dem Update auf ApoFAKT-Version 5.4.9.2 bitte passende ConnectX-Version 2.1.8.0 installieren.

---

# Version 5.4.8.0 und ConnectX 2.1.6.0 (öff. am 23.03.2026)

## Hotfix 5.4.8.3

### ApoFAKT
- [x] __#3035__ - Korrektur der Berechnung bei unterschiedlichen Relativbezügen während der PZN-Substitution in Neues Rezept.

## Hotfix 5.4.8.2 

### ApoFAKT
- [x] __#2898__ - Einrichtung neuer Artikeltypen im externen Artikelstamm: 'fester mg-Preis', 'Gruppe A (frei verfügbar), 'Gruppe B (frei verfügbar)', 'Gruppe C (frei verfügbar)'.
- [x] __#2917__ - Erzwingung der Eingabe von Kostenstelle bei der Rezepttaxierung. Einrichtung einer neuen Option 'Kostenstelle' als Pflichtfeld in den  Optionen - Taxierung.
- [x] __#2952__ - Standardmäßige Speicherung der Kopierrichtung: @Rezept - körperliches Rezept bei erster Nutzung in der Datenübernahme.
- [x] __#2959__ - Korrekturen beim Import der ASV-Teamnummer aus externer Datenquelle (UK Köln) in den externen Patientendaten.

### Privatabrechnung und GKV Zuzahlung
- [x] __#2946__ - Erweiterung des Excel-Exports in der Buchungsliste um ein neues Feld 'Abrechnungsmonat'.

### Statistik und Auswertungen
- [x] __#2953__ - Einrichtung eines neuen Feldes 'Kostenstelle' in den Benutzeransichten.

## Hotfix 5.4.8.1 

### ApoFAKT
- [x] __#2934__ - Korrektur beim Filtern der Rezeptliste (Flackern in Neues Rezept bei einer großen Datenmenge).

## Version 5.4.8.0 

### E-Rezept / E-Verordnungen
- [x] __#2734__ - Einrichtung der KIM-Konfiguration.
- [x] __#2797__ - Optimierungen im Modul E-Verordnung → Dispensierung 'F4 Dispense'/'F5 Freigabe'.
- [x] __#2801__ - Optimierungen im E-Rezept Verknüpfungstool.
- [x] __#2817__ - Einbau von fehlenden Zusatzattributen, wenn mehr als eine PZN auf dem eRezept angefordert werden.
- [x] __#2823__ - Formatierung der Anforderung-XML in den Rezeptanforderugen.
- [x] __#2826__ - Übernahme von ärztlichen Dosierungsangaben ins Rosa Rezept in eVerordnungen/Rezeptanforderungen.
 
### ApoFAKT
- [x] __#2357__ - Ersetzung des Pseudo-Geburtsdatums durch Leerzeile in 'Rezept suchen'.
- [x] __#2739__ - Eindeutige Kennzeichnung des Buttons zum Löschen aller Sortierungen.
- [x] __#2766__ - Ersetzung des Pseudo-Abgabedatums durch eine Leerzeile in ApoCONNECT - @Rezept. 
- [x] __#2769__ - Deaktivierung der Zuzahlungsbefreiung wg. FB-Unterschreitung in Zubereitungen.
- [x] __#2770__ - Button 'Zuzahlungsbefreiung prüfen' zeigt Info, wenn Patient befreit ist.
- [x] __#2777__ - Darstellung von FHIR-Bundle (Anfrage) aus der RED-Schnittstelle.
- [x] __#2782__ - Excel-Export des letzten Anwender-Kommentars aus dem Verlauf - Spalte 'Beschreibung'.
- [x] __#2783__ - Berücksichtigung von Wirkstoffmengen bei den Fertigarzneimitteln in der PZN-Substitution.
- [x] __#2802__ - Erweiterung der Filtermöglichkeiten nach Status 'eRezept fehlt'.
- [x] __#2804__ - Neue Warnmeldung bei Änderung der Rezeptart von Patienten (PKV->GKV) und neue Icons in der Spalte PKV/GKV in den externen Patientenstammdaten.
- [x] __#2808__ - Hilfsmittelstamm ABDA ohne Versionsdatum.
- [x] __#2811__ - Hinzufügen von Spalten, Filtern sowie Excel-Export von Feldern: 'Kostenstelle' und 'Fallnummer' in Neues Rezept.
- [x] __#2818__ - Zentrale Deaktivierung des alten Schedulers.
- [x] __#2821__ - Automatische Entfernung von Leerzellen beim Erzeugen der Multiformel im Tax-Checker.
- [x] __#2824__ - Korrektur bei der Filterung nach NES Status 'UNDEFINED'.
- [x] __#2835__ - Neue Platzierung des Buttons 'Abbrechen' in den Hilfsmittelstammdaten.
- [x] __#2843__ - Einrichtung einer neuen Spalte 'RezeptID' in Neues Rezept.
 
### Privatabrechnung und GKV Zuzahlung
- [x] __#2837__ - Herunterladen von Wörterbüchern in der Privatabrechnung.
 
### ZYTO-Schnittstelle
- [x] __#2637__ - Korrektur bei der Übernahme des Hilfsmittelkennzeichens bei Taxierung von Hilfsmitteln aus der ZYTO-Schnittstelle (ZENZY).
 
### Statistik und Auswertungen
- [x] __#2771__ - Neue Berechnung des Rohertrages anhand taxierter K-Rezepte in der Arztstatistik. 
- [x] __#2836__ - Anzeige des Rohertrages 'RR Pos' in den Benutzeransichten.
 
### ConnectX
- [x] __#2680__ - Einrichtung einer neuen Option im Scheduler: Datensicherungen nach X Tagen löschen.
- [x] __#2747__ - Erstellen von fehlenden Ansichten V_PC_RECHNUNGEN_0XXXX in der Datenabholung.
- [x] __#2748__ - Hinzufügen der fehlenden Spalte "iAlterPZN" in die WWS-Datenbank bei dem Preisänderungsdienst.

Hinweis: Bei dem Update auf ApoFAKT-Version 5.4.8.3 bitte passende ConnectX-Version 2.1.6.0 installieren.
 
---

# Version 5.4.7.0 und ConnectX 2.1.0.0 (öff. am 10.12.2025)

## Hotfix 5.4.7.2 
 
### Privatabrechnung und GKV Zuzahlung
- [x] __#2640__ - Direktabrechnung PKV: Einrichtung/Freischaltung des Datenabrufs für das Modul 'Buchungsliste'.
- [x] __#2779__ - Freischaltung des neuen Moduls 'Buchungsliste'.

## Hotfix 5.4.7.1
 
### E-Rezept / E-Verordnungen
- [x] __#2759__ - Korrektur der Fehlermeldung beim Hinzufügen einer eVerordnung (iRezeptID) zu bestehendem Rezept in den eVerordnungen.

### ApoFAKT
- [x] __#2752__ - Entfernung einer Warnungsmeldung beim Speichern eines Rezeptes in Neues Rezept.
- [x] __#2757__ - Einlesen der ASV-Teamnummer in externen Patientenstammdaten aus einer externen Datei aufgrund des KIS-Updates ab 2026.

## Version 5.4.7.0

### E-Rezept / E-Verordnungen
- [x] __#2421__ - Korrektur der Fehlermeldung beim Austauschen des eRezeptID nach dem Storno in der Zyto-Schnittstelle.
- [x] __#2625__ - Korrektur der Fehlermeldung bei fehlenden Patientendaten in der Maske Abgabe Scanner.
- [x] __#2635__ - Einrichtung des Zeilenumbruchs im Feld 'Chargennummer' in der Dispensierung.
- [x] __#2638__ - Anzeige der Rezepturbestandteile in der Maske 'Charge und Verfallsdatum' bei dem Dispensieren über den Button 'F4 Dispense (ApoFAKT)'.
- [x] __#2641__ - Sperre des Buttons 'Taxierung stornieren' bei dem NES-Status 'WARTET AUF UBERTRAGUNG' (nach Freigabe).
- [x] __#2687__ - Neue Platzierung des Reiters 'PZN' unter der Legende; Spalten verschiebbar und Reihenfolge der Reiter überarbeitet.

### ApoFAKT
- [x] __#2572__ - Abschaltung alter Scheduler- und Datenabholungslogik in ApoFAKT.
- [x] __#2593__ - Sperre der Taxierung von FAM in Neues Rezept, wenn keine Taxierungsformel vorhanden.
- [x] __#2632__ - Anpassung der Belegnummer-Endung für weitere Transfer-Kunden.
- [x] __#2636__ - Protokollierung des Stornovorgangs nach 'Taxierung stornieren' im Verlauf im E-Rezept-Bereich (Neues Rezept).
- [x] __#2643__ - Einrichtung einer Meldung bei Substitutions-Zubereitungen beim Taxieren von den Rezepturen in Neues Rezept.
- [x] __#2659__ - Einrichtung eines neuen Artikeltypes "Impfstoffe" im externen Artikestamm.
- [x] __#2660__ - Hilfsmittel-Status 7 bei der Option "BSNR, KassenGRP abspeichern" in der Taxierung nicht mehr mit übernommen.
- [x] __#2671__ - Einrichtung eines neuen Feldes 'Kostenstelle' in den Organisationseinheiten.
- [x] __#2672__ - Einrichtung einer neuen Combobox 'als Kostenstelle übernehmen' in den Arztstammdaten/Organisationseinheiten.
- [x] __#2685__ - Zugriff auf externe Patientendatenschnittstelle der Benutzer in den Benutzereinstellungen eingeschränkt.
- [x] __#2691__ - Darstellung der AV-Meldung (außer Vertrieb) beim Taxieren in den Musterrezepturen.
- [x] __#2708__ - Zugriff auf die Verwaltung der Arztstammdaten (Anlegen/Bearbeiten/Löschen) in den Benutzereinstellungen eingeschränkt.
- [x] __#2710__ - Spalte 'Geb.frei': Parameter 'NEIN' in den Musterrezepturen: leer gelassen.

### Statistik und Auswertungen
- [x] __#2601__ - Neuordnung der Felder in den Benutzeransichten mithilfe von Kategorien.
- [x] __#2707__ - Einrichtung eines separaten Windows-Registry Eintrags in den AMG-Daten/Zyto-Schnittstelle und Anpassung des Pfades.
- [x] __#2716__ - Erweiterung der Spalte 'SAMGDATA' in den AMG-Daten - neue Feldgröße bis zu 10000 Zeichen .

### ConnectX
- [x] __#2644__ - Einrichtung einer neuen Option 'Timeout (in Sekunden)'.
- [x] __#2677__ - Neuerungen ab Version 2.0.8.0 vorgenommen.
- [x] __#2679__ - Preisänderungsdienst: Korrektur des Indizierungsfehlers (Cluster) beim Erstellen der leeren ABDA-Datenbankstruktur.
- [x] __#2706__ - Erweiterung des Schemas in ConnectX um das Feld AVSERezeptId.
- [x] __#2709__ - Korrektur der Fehlermeldung 422 'Unprocessable Entity' in der CnX-Datenabholung.
- [x] __#2712__ - Korrektur der Fehlermeldung beim Aktualisieren des Preisänderungsdienstes nach Anpassung der Felder in der Datenbank WWS_ABDA_DB.
- [x] __#2713__ - Schnittstellenanpassung BD Cato in Bezug auf LANR.
- [x] __#2722__ - Vollständige Stapelverfolgung eines Fehlers: 'AggregateException abgespeichert.
- [x] __#2731__ - TCP-basierte Schnittstelle: Korrektur des Fehlers bei dem Import von externen Patientendaten. 

Hinweis: Bei dem Update auf ApoFAKT-Version 5.4.7.2 bitte passende ConnectX-Version 2.1.0.0 installieren.

--- 

# Version 5.4.6.3 und ConnectX 2.0.9.5 (öff. am 19.11.2025)
## Hotfix zur Version 5.4.6

### ApoFAKT 
- [x] __#2726__ - Rezepturenstatistik - Korrektur des Fehlers in der Summierung von Taxe. 

### ConnectX
- [x] __#2723__ - ConnectX: neue Option 'Time-Out' editierbar gemacht.
Hinweis: Bei dem Update auf ApoFAKT-Version 5.4.6.3 bitte passende ConnectX-Version 2.0.9.5 installieren.
 
# Version 5.4.6.2 und ConnectX 2.0.9.0 (öff. am 29.10.2025)

### E-Rezept / E-Verordnungen 
- [x] __#2687__ - eVerordnungen: Reiter 'PZN' unter die Legende platziert und Reihenfolge der Reiter überarbeitet.

### ApoFAKT
- [x] __#2681__ - Neues Rezept: Berechnung der Taxe beim Kopieren des Rezepts mit dem Verwurf über die Taste Sh+ F4 korrigiert.
- [x] __#2692__ - Neues Rezept: beim Kopieren eines Rezeptes Verwurf mit kopieren: Layout angepasst. 

# Version 5.4.6.1 (öff. am 08.09.2025)

### E-Rezept / E-Verordnungen
- [x] __#2414__ – Erweiterung der Legende um neue Status-Icons: „wartet auf Übertragung“, „wartet auf Signatur“, „storniert“ sowie „QeS durchgeführt“.
- [x] __#2458__ – Einführung des Moduls „Abgabe Scanner“ zur standardisierten Erfassung von Verordnungsdaten über Scan-Prozesse (z. B. Barcode/Matrixcode). Dieses Modul dient der vereinfachten Übernahme von Rezeptinformationen.
- [x] __#2472__ – Automatischer Trigger für das Zusatzattribut 15 (von Zuzahlungspflicht befreit) implementiert. Dadurch wird die korrekte Abbildung der Zuzahlungsbefreiung im Workflow sichergestellt.
- [x] __#2479__ – Dispensierung nun auch direkt in ApoFAKT (lokal) möglich. Integration von Chargenerfassung sowie Tastenkombination F4 Dispense (ApoFAKT).
- [x] __#2480__ – Sichtbarkeit und Rückverfolgbarkeit von QeS-Signaturen: Neue Spalte zur Abbildung der Signaturinformationen in der Übersicht.
- [x] __#2483__ – Darstellung des KIM-Status bei Rezeptanforderungen inklusive Anzeige der letzten Ausführung.
- [x] __#2499__ – Anpassung der Meldungen im Rahmen der Rezeptvalidierung über die RED-Schnittstelle.
- [x] __#2530__ – Ergänzung eines Buttons „XML (gematik)“ zur direkten Ausgabe bzw. Validierung der Verordnungsdaten im gematik-XML-Format. Dient zur technischen Nachvollziehbarkeit und Testbarkeit.
- [x] __#2541__ – Implementierung eines Scan-Moduls zur Erfassung von Chargen- und Verfalldaten innerhalb von ApoFAKT (lokal). Dies ermöglicht eine strukturierte Erfassung im Rahmen der Dispensierung.
- [x] __#2573__ – Anpassung der Meldungs- und Steuerlogik für SOK-Fälle (Sonstige Kostenträger) bei der Abbildung der Umsatzsteuer (19 %). Dies gewährleistet eine regelkonforme Abrechnung.

### ApoFAKT
- [x] __#2416__ – Entfernung weiterer nicht benötigter Module zur Verschlankung des Systems.
- [x] __#2425__ – Entfernen der Option „% Multiplizieren“ in der Rezeptur-Taxierungsmaske zur Vermeidung von Berechnungsfehlern.
- [x] __#2426__ – Umbenennung der Spaltenbezeichnung „mg-Preis/Pack.“ in „ZYTO (mg-Preis/Pack.)“ zur eindeutigen Zuordnung.
- [x] __#2427__ – Sperre der Eingabe des Faktors 0 beim Taxieren, um fehlerhafte Datensätze auszuschließen.
- [x] __#2459__ – Ergänzung eines Buttons „an RED-Verordnungsmodul übertragen“ für den E-Rezept-Bereich zur direkten Weitergabe an die RED-Schnittstelle.
- [x] __#2486__ – Erweiterung der RED-Schnittstelle: Einrichtung von Organisationseinheiten (OE) sowie Option „OE-Import“ zur Synchronisierung zwischen ApoFAKT und RED.
- [x] __#2579__ – Entfernung der Spalte „MwSt.“ aus der Summenzeile in der Taxierungsübersicht zur Übersichtlichkeit.
- [x] __#2587__ – Klarstellung in den Artikelstammdaten: Erweiterung der Bezeichnung „EEK“ auf „EEK (Brutto)“.
- [x] __#2591__ – Dienstprogramme: Apotheken - Mehrwertsteuer-Kontrolle im ApoFAKT E- und Papierrezepte: Stammdaten-Standardsteuersatz eingerichtet.
- [x] __#2592__ – Belegnummer-Endung für Transfer-Kunden angepasst.

### Privatabrechnung und GKV Zuzahlung
- [x] __#2466__ – Erweiterung der Filtermöglichkeiten: Rechnungsstatus sowie Inkasso-Status (Ja/Nein, offene Posten).
- [x] __#2467__ – Filterung nach Vornamen nun auch in Kombination mit anderen Parametern möglich.
- [x] __#2492__ – Ergänzung der fehlenden Spalte „PIC-Nummer“ in der Rechnungsübersicht.
- [x] __#2506__ – Option zur Deaktivierung des Feldes „Kommentar“ auf der Zuzahlungsrechnung hinzugefügt.
- [x] __#2535__ – Korrektur in der Zuzahlungsberechnung: Bei Fertigarzneimitteln wird der jeweilige Taxierungsfaktor nun korrekt berücksichtigt.
- [x] __#2553__ – Suchfunktion bei Rechnungen um das Filterkriterium Vorname erweitert.
- [x] __#2557__ – HRAB wird bei der Rohertragsberechnung im PKV-Bereich nicht länger berücksichtigt.

### ZYTO-Schnittstelle
- [x] __#2513__ – Erweiterung der bestehenden Herstellungsschnittstelle um die Übermittlung von Chargendaten (Chargennummer) im ZME-Segment über Zenzy.
- [x] __#2535__ – Korrektur bei der Berechnung der Zuzahlung im Rahmen von Fertigarzneimittel-Taxierungen (Berücksichtigung des Faktors).

### Statistik und Auswertungen
- [x] __#2477__ – ApoCONNECT: Erweiterung um einen Excel-Export für Nachverknüpfungen von @Rezept-Daten.
- [x] __#2521__ – Rezepturenstatistik: Anzeige des Patientennamens bei der Auswahl „nach Rezept“.
- [x] __#2595__ – Ergänzung von Präfixen (z. B. FAM-, RR-) zu Variablen in den Benutzeransichten zur eindeutigen Differenzierung.

---

# Version 5.4.5.1 (öff. am 04.08.2025)
- [x] __#2493__ - Neues Rezept: Korrektur im Falle einer umgekehrten Reihenfolge von PZNs nach Kopiervorgang.
- [x] __#2501__ - Neues Rezept: Korrektur bei der Sortierung von Spalten nach Hinzufügen neuer Spalten zu einer Tabelle.

# Version 5.4.5.0 (öff. am 30.07.2025)   
- [x] __#1851__ - eVerordnungen: neue Spalten 'Farben' (blau, grün, rot) zum Markieren einzelner E-Rezepte eingerichtet.
- [x] __#1866__ - Benutzeransichten: Artikelname in Rezepturen mit angezeigt.
- [x] __#1904__ - ABDA-Artikelstamm: Wirkstoffeinheit von PZN 08627744 richtig dargestellt.
- [x] __#2030__ - Patientenstammdaten: Fehler bei dem Zusammenführen von Duplikaten, wenn keine Duplikate vorhanden, korrigiert.
- [x] __#2095__ - Neues Rezept: Anpassung der Fehlermeldung nach manuellem Entfernen des SOK auf dem AMG-Rezept.
- [x] __#2100__ - Neues Rezept: Erstellen von leeren Chargennummern/Verfallsdaten sowie Bearbeiten von Chargennummern/Verfallsdaten nach Freigabe gesperrt.
- [x] __#2181__ - Neues Rezept: Neue Rezeptur - Fehlermeldung bez. unvermeidbarem Verwurf angepasst.
- [x] __#2209__ - Rezeptanforderung: das Feld 'BundleID' als Spalte und in der Suchfunktion eingebaut.
- [x] __#2230__ - Zyto-Schnittstelle: das Feld 'eRezeptID' als Filter eingerichtet.
- [x] __#2233__ - eVerordnungen/Neues Rezept: Zeichenfolge der Chargennummer der Packung eingeschränkt.
- [x] __#2252__ - eVerordnungen: Format des leeren Verfallsdatums angepasst.
- [x] __#2261__ - Neues Rezept: Fehler bei dem Doppelklick auf den Link über NES-Status in die eVerordnungen korrigiert.
- [x] __#2282__ - Neues Rezept: bei Patienten < 18 J. ist jetzt der Button 'Zuzahlungsbefreiung prüfen' gesperrt.
- [x] __#2288__ - Neues Rezept: FiveRX-Fehlermeldungen - Datum in den Klammern hinzugefügt.
- [x] __#2304__ - ConnectX: Kassenwechsel - Einlesen der Kassendaten über die ZYTO-Schnittstelle (XML-CATO) korrigiert.
- [x] __#2305__ - Neues Rezept: Hinweis bei der Übernahme von Artikeltyp bei der Substituierten-PZN Günstigere-Prüfung (z. B. Biosimilars) eingebaut.
- [x] __#2309__ - Neues Rezept: Fehlermeldung, wenn das Verordnungsdatum bei AMG-Rezepten nach dem Herstellungsdatum liegt, entfernt.
- [x] __#2318__ - Neues Rezept: Berechnung des EEK bei dem Rohertrag und den Taxierungsformeln korrigiert.
- [x] __#2322__ - CnX-Dienste: Fehlermeldung beim Kundendatenimport korrigiert.
- [x] __#2323__ - eVerordnungen: fehlerhafte Prüfung der Zusatzattribute 1–4 bei Zytostatika-Rezepturen korrigiert.
- [x] __#2325__ - Neues Rezept: Ergänzung des NES-Status um 'WARTET AUF ÜBERTRAGUNG'.
- [x] __#2327__ - eVerordnungen: ein neuer FiveRX-Status 'NICHT_ABRECHENBAR' eingerichtet.
- [x] __#2328__ - Zyto-Schnittstelle: Übernahme des Kommentars aus der ZYTO-Schnittstelle in den Excel-Export.
- [x] __#2333__ - Rezept suchen: Fehler bei der Anzeige von e-Rezept-Nummer korrigiert.
- [x] __#2332__ - Neues Rezept: SOK '6460518' nur mit dem Faktor 11 zugelassen.
- [x] __#2343__ - Zyto-Schnittstelle: Übernahme der Wirkstoffmenge bei FAM-Mehrfachpackungen aus der ZYTO-Schnittstelle in ApoFAKT korrigiert.
- [x] __#2344__ - eVerordnungen: Trigger mit den Zusatzattributen (1-4) bei FAM-Rezepten erstellt.
- [x] __#2345__ - Neues Rezept: Fehler beim 'Rezept kopieren' von FAM - Rohertrag doppelt, korrigiert.
- [x] __#2354__ - Rezeptanforderungen: Fehler bei der Suche nach eRezeptID korrigiert.
- [x] __#2357__ - Standardansichten: Rezept suchen - Pseudo-Geburtsdatum durch Leerzeile ersetzt.
- [x] __#2369__ - Neues Rezept/Auswertungen: Preishistorie (Button Online) entfernt.
- [x] __#2377__ - eVeordnungen: Tippfehler in der Spalte 'Berufsbezeichnung' korrigiert.
- [x] __#2381__ - Zyto-Schnittstelle: Definition des Feldes 'Kostenträgerart (KK-Typ)' eingerichtet.
- [x] __#2382__ - eVerordnungen: automatische Korrektur der Zuzahlung beim Setzen von dem Zusatzattribut 15 (Schlüssel 1) im E-Rezept eingerichtet.
- [x] __#2384__ - Ext. Artikelstamm: Historie für Zuzahlungsbefreiung bei Festbetragsartikeln eingepflegt.
- [x] __#2385__ - Zyto-Schnittstelle: Datenimport aus 2 verschiedenen KIS-Systemen - zwei Schnittstellen ermöglicht.
- [x] __#2391__ - Neues Rezept: Option 'Zuzahlung x Zähler' für Rezepturen bei Mehrfachverordnungen eingerichtet.
- [x] __#2392__ - Neues Rezept: Prüfung des SOKs bei der Auseinzelung umformuliert.
- [x] __#2395__ - eVerordnungen: Erweiterung der ärztlichen Signaturanzeige (XML-Darstellung) – vollständige Darstellung von Autor und Attester bei E-Rezepten eingerichtet.
- [x] __#2409__ - eVerordnungen: Neuer Endezeitpunkt 'Accounting' in ApoFAKT-Online aus ApoFAKT angebunden.
- [x] __#2410__ - eVerordnungen: neue Icons für NES-Status 'WARTET AUF SIGNATUR' eingerichtet.
- [x] __#2411__ - Neues Rezept: Button 'Korrektur' für den Fall: NES_STATUS = ABRECHNUNG_ABGEBROCHEN entsperrt.
- [x] __#2415__ - Konfigurationsparameter für die ApoFAKT-Online REST-Schnittstelle.
- [x] __#2418__ - eVerordnungen: Darstellung der ärztlichen Verordnung (in NES-Format).
- [x] __#2431__ - CnX-Dienste: Optimierung der Eingabe der Uhrzeit in dem Scheduler.
- [x] __#2433__ - CnX-Dienste: CnX-Preisänderungsdienst: Datum des Einspielens 'Aktualisiert am' eingefügt.
- [x] __#2434__ - CnX-Dienste: CnX-Scheduler - Ereignisprotokoll um Auswertungszeitraum "letzte X Tage, etc." erweitert.
- [x] __#2435__ - Ereignisanzeige: Filter -'Beschreibung beinhaltet' eingebaut.
- [x] __#2441__ - Neues Rezept/eVerordnungen: SOK 09999011 mit allen Mehrwertsteuersätzen im E-Rezept zulässig.

---

# Version 5.4.4.0 (öff. am 11.03.2025)
- [x] __#1688__ - Zyto-Schnittstelle: die PatientenNr. bearbeiten - die PatientenNr. mit übernommen.
- [x] __#1881__ - Tax-Checker: das Feld für "FAM" hinzugefügt.
- [x] __#2008__ - Tax-Checker: Korrektur der Formelberechnung von EK-APU.
- [x] __#2074__ - Neues Rezept: Zuz.-Rechnung: bei mehrseitigen Rechnungen die Seitenzahl und die Rechnungsnummer auf jeder Seite gedruckt.
- [x] __#2193__ - Neues Rezept: Filter für NES-Status in der Taxierungsübersicht eingerichtet.
- [x] __#2194__ - Rezeptanforderungen: Benutzeranzeige im E-Rezept-Modul.
- [x] __#2195__ - eVerordnungen: Dispensierungsinformation - Darstellung von Chargen- und Verfallsdaten.
- [x] __#2211__ - Ext. Artikelstamm: Hausliste - Excel-Export um ein Feld 'EK' (ApoEK) erweitert.
- [x] __#2222__ - Rezepturenstatistik: Roherträge ermittelt.
- [x] __#2235__ - eVerordnungen: Darstellung des Zuzahlungsstatus – Rubrik E-Verordnung (Digitales Muster 16).
- [x] __#2244__ - eVerordnungen: Dispensierungsinformationen - Verfallsdaten, wenn vorhanden, mit angezeigt.
- [x] __#2246__ - eVerordnungen: Korrektur der Datumsbeschreibung - Dispensierungsdatum und Ausstellungsdatum.
- [x] __#2272__ - eVerordnungen: Fehlermeldung nach Öffnen der XML-Maske (Dispensierungsinformationen) korrigiert.
- [x] __#2281__ - eVerordnungen: Zusatzatributte bei den Beschaffungskosten (PZN 09999637) auf dem FAM-Rezept nicht mehr automatisch hinzugefügt.

---

# Version 5.4.3.1 (öff. am 31.01.2025) 
- [x] __#2182__ - Neues Rezept: Chargennr./Verfallsdaten nach Zuordnen eines eRezeptID wieder mit angezeigt.
- [x] __#2183__ - eVerordnungen: Darstellung von ASV-Arztdaten aus dem E-Rezept.
- [x] __#2201__ - Zyto-Schnittstelle: Chargenübermittlung - Fehler bei dem Parameter 'Verwurf automatisch berechnen' korrigiert.
- [x] __#2202__ - eVerordnungen: Arztübernahme beim Taxieren eines eRezeptes (ASV-Rezept).
- [x] __#2203__ - Arztstammdaten: ASV-eRezept: Umbenennung der Felder - ASV-Teamnummer und ASV-Fachgruppennr.
- [x] __#2207__ - Zyto-Schnittstelle: Fehler bei der Berechnung des Faktors von Menge "pcs of package" bei FAMs korrigiert.

# Version 5.4.3.0 (öff. am 28.01.2025) 
- [x] __#2068__ - Kassengruppen: Taxformeln in Kassengruppen einlesbar.
- [x] __#2080__ - Korrektur zu #2061 (eVerordnungen: Substitutionsliste bei der Taxierung von eRezept (FAM - PZN) mitberücksichtigt).
- [x] __#2081__ - Korrektur zu #2075 (eVeordnungen: Korrektur beim Setzen des AutIdem Kreuzes und HilfsmittelKZNs beim Taxieren).
- [x] __#2117__ - Neues Rezept: Hinweis auf eine Zuzahlungsermäßigung im Rezept eingebaut.
- [x] __#2121__ - Privatabrechnung: Korrektur bei der Anzeige von Rechnungsnummern.
- [x] __#2125__ - Neues Rezept: Betrag der 'Zuzahlung' pro FAM mitangezeigt.
- [x] __#2133__ - eVerordnungen: Warnung bei der Apothkenennummeränderung beim Taxieren des eRezeptes eingebaut.
- [x] __#2134__ - Taxierung: Organisationseinheiten eingerichtet.
- [x] __#2135__ - eVerordnungen - Direktzuweisung: Änderung der Apotheken-Nummer ermöglicht.
- [x] __#2155__ - Neues Rezept: Organisationseinheiten - Auswahlbox eingerichtet.
- [x] __#2159__ - eVerordnungen - Rezeptänderungen: Combobox bei der Rücksprache eingebaut.
- [x] __#2163__ - ApoCONNECT - @-Rezept: eine neue Spalte 'Apothekennummer'in Excel/CSV-Datei eingebaut.
- [x] __#2165__ - eVerordnungen: Korrektur bei den doppelten eRezeptIDs vorgenommen.
- [x] __#2167__ - eVerordnungen - Rezeptänderung: Kommentare bei dem eRezept nicht mehr automatisch als Rezeptänderung betrachtet.

---

# Version 5.4.2.3 (öff. am 19.12.2024) 
- [x] __#2118__ - eVerordnungen: Fehler beim Setzen des Zusatzattributs in Bezug auf die Gebührenbefreiung im eRezept korrigiert.

# Version 5.4.2.2 (öff. am 25.11.2024 ) 
- [x] __#2113__ - Zyto-Schnittstelle: Berechnung des Faktors bei den FAMs aus Zyto anhand der Menge (Einheit 'pcs of packages').

# Version 5.4.2.1 (öff. am 22.11.2024) 
- [x] __#2077__ - eRezept: FAM aus Zyto-Schnittstelle - Chargen- und Verfallsdaten aus der Schnittstelle mit übernommen.
- [x] __#2103__ - Neues Rezept: eine neue Spalte 'eRezeptID' im Excel- und CSV-Export eingebaut.

# Version 5.4.2.0 (öff. am 20.11.2024) 
- [x] __#1612__ - @Rezept: Korrektur der Verknüpfungen von doppelten Datensätzen (körperliche Rezepte) vorgenommen.
- [x] __#1862__ - eVerordnungen: Korrektur bei dem Wechseln des Rezepttypes (eRezept/Rezept) vorgenommen.
- [x] __#1873__ - Tax-Checker: Zeilen aus einem Vertrag in einen anderen oder anderen bestehenden Vertrag kopierbar gemacht.
- [x] __#1966__ - Rezeptanforderungen: automatische Aktualisierung der Daten.
- [x] __#1990__ - eVerordnungen: neue Schlüssel von Rezeptänderungen zum 01.11.2024 eingerichtet.
- [x] __#1991__ - eVerordnungen: Rezeptänderungen - Rücksprache halten auf true/false setzen.
- [x] __#1994__ - eVerordnungen: Übernahme der PZN-Arzneimittelinformation bei der Dispensierung vor der Taxierung des eRezeptes.
- [x] __#2029__ - Neues Rezept: PZN Reiter - zwei neue Spalten über Rabattverträge: 'PreisKNZ' und 'Rabattvertrag HA3' eingebaut.
- [x] __#2031__ - Neues Rezept: PZN Reiter - Rohertrag als Summe ermittelt.
- [x] __#2043__ - Ext. Artikelstamm: Preishistorie - falsche Anzeige und Berechnung von historischen Daten des Festbetrages korrigiert.
- [x] __#2044__ - Neues Rezept: Hilfsmittelkennzeichen wieder wie früher aufs Rezept (in das aut-idem-Feld) gedruckt.
- [x] __#2046__ - CnX-Dienste: CnX-Preisänderungsdienst - Optimierungen vorgenommen.
- [x] __#2049__ - Zyto-Schnittstelle: Übernahme von Charge und Verfallsdatum für SAP eingerichtet.
- [x] __#2052__ - eVerordnungen: ein neues Zusatzattribut 'Teilmengenabgabe' eingebaut.
- [x] __#2055__ - CnX-Dienste: CnX-Scheduler - Fehler bei der Laufzeit korrigiert.
- [x] __#2056__ - Verordnungsliste: Feld 'Benutzername' in die Verordnungsliste sowie im Excel-Export eingebaut.
- [x] __#2057__ - eVerordnungen/Neues Rezept: Korrektur bei der Reihenfolge von Meldungen (Freigabe/Dispensieren).
- [x] __#2061__ - eVerordnungen: Substitutionsliste bei der Taxierung von eRezept (FAM - PZN) mitberücksichtigt.
- [x] __#2065__ - Neues Rezept: Gültigkeitszeitraum des Rezeptes - Fehlermeldung auf Warnungsmeldung geändert.
- [x] __#2067__ - Ext. Artikelstamm: erweiterte Suche - Fehler bei der Suche nach MG-Menge des Wirkstoffes korrigiert.
- [x] __#2070__ - ApoFAKT: Darstellung von 'Rechenzentrum-IK' bei den Transferkunden.
- [x] __#2073__ - Zyto-Schnittstelle: fehlende eRezeptID nach Zuordnen und Taxieren des eRezeptes eingebaut.
- [x] __#2075__ - eVeordnungen: Korrektur beim Setzen des AutIdem Kreuzes und HilfsmittelKZNs beim Taxieren.
- [x] __#2082__ - Neues Rezept: neuer Reiter 'Charge' und 'Verfallsdatum' eingebaut.
- [x] __#2083__ - Neues Rezept: neue Rezeptur - 'Charge' und 'Verfallsdatum' mit angezeigt.
- [x] __#2091__ - eVerordnungen/Zyto-Schnittstelle: Übernahme des Abgabedatums aus der Dispensierung.
- [x] __#2097__ - Neues Rezept: Format des Verfallsdatums bei den Verwürfen angepasst.

---

# Version 5.4.1.0 (öff. am 13.08.2024) 
- [x] __#1875__ - Tax-Checker: Korrektur bei der Zeilenauswahl im Tax-Checker.
- [x] __#1976__ - Zyto-Schnittstelle: Betriebsart CYPRO eingerichtet.
- [x] __#1986__ - Neues Rezept: Kommentar hinzufügen - Rechtschreibfehler korrigiert.
- [x] __#1987__ - eVerordnungen/Neues Rezept: Hinzufügen/Bearbeiten der Zusatzattribute vor dem Taxieren eines eRezeptes gesperrt.
- [x] __#1995__ - eVerordnungen - eRezept taxieren: FAM Rechtsschreibfehler korrigiert.
- [x] __#1996__ - Neues Rezept: Rohertrag - EEK von einem eingesetzten Artikel mitberücksichtigt.
- [x] __#1998__ - Ext. Artikelstamm: Rabattverträge Zytostatika - F5 Ersetzen: Suche der Rabattartikel (HA3) nach KassenIK und Region.
- [x] __#1999__ - Apotheken: ein neues Feld 'Region (HA3)' für Rabattartikel (HA3) eingerichtet.
- [x] __#2001__ - Neues Rezept: AMG Rezept - Meldungen in Bezug auf die Rabattartikel (HA3) eingebaut.
- [x] __#2004__ - Neues Rezept: Korrektur der Rohertragsberechnung, wenn Anzahl von Packungen (FAM) >1.
- [x] __#2007__ - Drei neue Felder: Rohertrag-Rez/Rohertrag-PZN/Rohertrag-RRPos in die Benutzeransichten hinzugefügt.
- [x] __#2012__ - Apotheken - Region: Bearbeiten des Regionsnamen gesperrt.

---

# Version 5.4.0.2 (öff. am 26.06.2024)
- [x] __#1959__ - Neues Rezept: Rohertrag in der Rezeptliste/Details mitangezeigt.
- [x] __#1964__ - Rezeptanforderungen: Optimierungen durchgeführt.
- [x] __#1972__ - eVerordnungen: Dispensierung bei der Auseinzelung - Dar. des ersten Artikels aus der Rezeptur genommen.

# Version 5.4.0.1 (öff. am 11.06.2024)
- [x] __#1967__ - Biosimilars/Referenzartikel: falsche REF-Preise bei historischer Taxierung korrigiert.

# Version 5.4.0.0 (öff. am 06.06.2024)
- [x] __#1869__ - Tax-Checker: Lücken in der Multiformel entfernt.
- [x] __#1895__ - Rezeptanforderungen: erneute Prüfung der Zusatzattribute bei der Rezeptanforderung.
- [x] __#1908__ - Rezeptanforderungen: Arzt/Fallnummner/PatID validiert.
- [x] __#1915__ - Neues Rezept: ein neues Feld 'AMG-Zeitstempel' im Excel-Export eingerichtet.
- [x] __#1928__ - Startpanel: Release Notes + Online Dienste aktualisiert.
- [x] __#1932__ - eVerordungen: fehlendes Feld 'Wirkstoffnummer' hinzufügt.
- [x] __#1938__ - Benutzeransichten: ein neues Feld 'ERezeptID' eingerichtet.
- [x] __#1940__ - ApoFAKT: neuer Reiter 'CnX-Dienste' hinzugefügt.
- [x] __#1941__ - CnX-Dienste: CnX-Scheduler als Windows Service eingerichtet.
- [x] __#1943__ - CnX-Dienste: CnX-Datenabholung eingerichtet.
- [x] __#1943__ - Zyto-Schnittstelle: Datenimport über TCP für die Zyto-Schnittstelle implementiert.
- [x] __#1945__ - CnX: REST API Schnittstelle implementiert.
- [x] __#1946__ - CnX Bibliotheken: Neuer SSHClient in die Datei "CnX.Tools.dll" geschoben.
- [x] __#1947__ - Neues Rezept: Rohertrag für Rezepturen ermittelt.
- [x] __#1948__ - Verordnungsliste: Summe des Rohertrages eingerichtet.
- [x] __#1956__ - Neues Rezept: Zuzahlungsbefreiung prüfen - Rückmeldung aus der Schnittstelle eingebaut.

---

# Version 5.3.13.1 (öff. am 15.05.2024)
- [x] __#1890__ - ConnectX - Korrektur bei der Übertragung der Rezepte (Datenabholung).
- [x] __#1864__ - eVerodnungen: Zusatzattribute - Korrektur der Fehlermeldung.
- [x] __#1902__ - Neues Rezept: zusätzliche Prüfung der KassenIK auf dem Rezept eingebaut.
- [x] __#1903__ - Neues Rezept: Taxierungsvariablen - IMPFRAB - Korrektur der Berechnung.

# Version 5.3.13.0 (öff. am 09.04.2024)
- [x] __#1864__ - Verordnungsliste: RezeptNr. in der Verordnungsliste eingebaut.
- [x] __#1526__ -TaxChecker - Einrichtung neuer Variablen  SSB, IMPF,HIM.
- [x] __#1761__ - eRezept - eVerordnungen: Ermittteln von Vertragskennzeichen anhand KBV_CS_SFHIR_KBV_STATUSKENNZEICHEN (Zusatzattribut für Ersatzverordnung).
- [x] __#1762__ - Neues Rezept: Korrektur bei der Ersatzverordnung - Zuzahlung darf nicht > 0 sein.
- [x] __#1820__ - eRezept - eVeordnungen: Schlüssel für Rezeptänderungen beim eRezept eingerichtet.
- [x] __#1833__ - eRezept - Zyto-Schnittstelle - eVerordnungen: Übernahme der eRezeptID ins Feld RezeptID.
- [x] __#1834__ - eRezept - eVerordnungen: Korrektur der Fehlermeldung/fehlendes rosa Rezept.
- [x] __#1835__ - eRezept - eVerordnungen: Korrektur der Fehlermeldung: ZYTO - eVerordnungen.
- [x] __#1838__ - eRezept - eVerordnungen: FRX Status hinzugefügt.
- [x] __#1839__ - eRezept - eVerordnungen: Bearbeiten von Zusatzattributen eingerichtet.
- [x] __#1840__ - eRezept - eVerordnungen - Optimierungen bei der Option "Suche nach".
- [x] __#1843__ - eRezept - eVerordnungen: Menüleiste umgebaut.
- [x] __#1849__ - Neues Rezept - Verlauf: Korrektur des Status beim Kopieren eines Rezeptes.
- [x] __#1850__ - eRezept/Neues Rezept - Zusatzattribute bearbeiten : Tooltip eingerichtet.
- [x] __#1854__ - eRezept - eVerordnungen: Zeile mit der laufenden Nummerierung pro PZN bei Zusatzattributen eingerichtet.
- [x] __#1856__ - Externer Artikelstamm: Bearbeiten des Layouts.
- [x] __#1859__ - Neues Rezept: Korrektur des Rundungsfehlers bei der Zuzahlung.
- [x] __#1860__ - Benutzeransichten: Währung bei dem Rezeptur-Faktor entfernt.

---

# Version 5.3.12.0 (öff. am 15.02.2024)
- [x] __#1811__ - Neues Rezept - Rezeptprüfung 28 Tage: Neue Prüfung, die erkennt, wenn zwischen Verordnungsdatum und Abgabedatum mehr als 28 Tage liegen. Hinweistext:
"Zwischen Verordnungs- und Abgabedatum liegen mehr als 28 Tage. Bitte prüfen Sie, ob das für diese Verordnung gültig ist."
- [x] __#1687__ - Externe Patienten - Spalte 'Einwilligung Datenweiterleitung' – Optimierung der Darstellung.
- [x] __#1749__ - Benutzeransichten: Anzeige der Beschreibung zu einer Benutzeransicht.
- [x] __#1790__ - Neues Rezept – Erweiterung des Excel-Exports um das Feld 'Benutzername'.
- [x] __#1797__ - eRezept - eVerordnungen – Verschieben der Spalte 'Kostenträgertyp'.
- [x] __#1799__ - Neues Rezept - eRezept: Storno von eRezept mit Status IN ABRECHNUNG/ABGERECHNET gesperrt.
- [x] __#1805__ - Neues Rezept - eRezept: Bearbeitung der Zusatzattribute eingerichtet.
- [x] __#1806__ - Neues Rezept - eRezept: Zusatzattribute - Prüfung/Validierung der Zusatzattribute (nach Technische Anlage 7).
- [x] __#1810__ - eRezept - eVerrodnungen: Zuzahlungsbefreiung (Korrektur): Zuzahlungsstatus aus der ärztlichen Verordnung richtig mitübernommen.
- [x] __#1812__ - eRezept - eVerordnungen: Darstellung der FiveRX-Status nach der Übertragung ans Rechenzentrum.
- [x] __#1816__ - eRezept - eVerordnungen: Optimierung beim Laden von Daten.
- [x] __#1819__ - eRezept – eVerordnungen: Korrektur - Faktor aus der ärztlichen Verordnung richtig mitübernommen.
- [x] __#1824__ - eRezept – eVerordnungen: (bugfix) Fehlermeldung beim Versuch ein storniertes Rezept erneut zu taxieren, korrigiert. 
- [x] __#1825__ - Neues Rezept - eRezept: Meldung beim Rezeptstorno angepasst.
- [x] __#1827__ - eRezept – eVerordnungen: Anzeige des Abgabedatums sowie der RezeptNr. auf dem rosa Rezept.
 
 ---

# Version 5.3.11.2 (öff. am  22.01.2024)
- [x] __#1795__ - Korrektur der Fehlermeldung bei der Auswahl der Musterrezeptur, Feld zzgl.Verwurf JA + Preisvergleich JA (GKV Rezept)

# Version 5.3.11.1 (öff. am  09.01.2024)
- [x] __#1763__ - Kopierfenster in Rezeptsuche ändern: die Kopierfunktion wird von nun an nur für das angeklickte Feld angeboten, 
nicht für alle Felder.
- [x] __#1775__ - Neues Rezept - Aufnahmenummer wurde auf Fallnummer umbenannt.
- [x] __#1782__ - Deadlock bei dem Programmstart wurde verhindert. 

# Version 5.3.11.0 (öff. am 29.11.2023)
- [x] __#1610__ - In der Rezeptliste werden stornierte Rezepte mitangezeigt (es wurde ein neuer Filter: 'Nur stornierte Rezepte anzeigen' eingerichtet).
- [x] __#1623__ - SOK ausfiltern: die SOK-PZN werden ausgefiltert.
- [x] __#1670__ - Es wurden unter Informationen Neuerungen deaktiviert und jetzt sind sie über die Webseite verfügbar.
- [x] __#1677__ - Zyto-Schnittstelle PKV Stückelung - bessere Auswahl der Packungsgrößen. Es werden bessere Kombinationen von Packungen bei der PKV-Stückelung vorgeschlagen.
- [x] __#1724__ - Neues Rezept - Kontrolle Artikel vor dem Drucken: neue Spalte. Es wurde eine neue Spalte Artikelinfo mit den Informationen aus ABDA-Artikelstamm eingerichtet.
- [x] __#1734__ - Zyto-Schnittstelle - fehlende ABDA bei den Komponenten.
- [x] __#1739__ - Auswertungen - Diagramm Fehler. Der Fehler bei der Reihenfolge der Monate wurde korrigiert.
- [x] __#1743__ - Bei Rezeptstorno kann man einen Stornogrund erfassen. Die Stornogründe werden unter Verlauf mitangezeigt.
- [x] __#1745__ - Tax-Checker Multiformel-Problem wurde gelöst (Syntaxfehler).
- [x] __#1754__ - PKV-Zyto-Schnittstelle-Optionen wurden getrennt sowohl für die Trägerlösungen, als auch für die Wirkstoffe und andere Komponenten umgebaut. 
PKV-Optionen: mg-genaue Übernahme/Aufrunden auf volle Packungseinheit/Stückelung geringster Preis/Stückelung geringster Verwurf
PKV-Optionen bei Trägerlösung: Ohne Aufrunden/Stückelung/Aufrunden auf volle Packungseinheit/Stückelung geringster Preis/Stückelung geringster Verwurf
- [x] __#1755__ - In der Taxierung/Rezeptliste werden die Materialkosten über Excel mitexportiert.
- [x] __#1756__ - Korrektur beim Ausdrucken von Aut-Idem-Kreuz auf dem Rezept. 
Grund: die aut idem Kreuze werden nicht an der richtigen Stelle gedruckt, wenn das SOK für steuerfrei als erste PZN steht. 
Das aut idem Kreuz ist dann immer um 1 Feld zu tief gedruckt und 3 aut idem Kreuz kann man gar nicht drucken, da das 3. dann unten rausfällt. 
Das Kreuz für den ersten Artikel muß an die erste Stelle vor dem Verordnungstext gedruckt werden.
- [x] __#1759__ - Bei den Zyto-Schnittstellen-Optionen wurde ein neuer Parameter: 'Bei PKV nach Hersteller filtern' eingebaut.
- [x] __#1765__ - Der Export in eine JSON-Datei wurde korrigiert.

---

# Version 5.3.10.1 (öff. am 06.11.2023)
- [x] __#1733__ - 
Neuer Parameter bei Zytoschnittstelle – Optionen: „Keine PKV-Stückelung bei Trägerlösung“
Über diese Option wird die PKV-Stückelung bei den Trägerlösungen ausgeschlossen, d.h. es wird im Verhältnis 1:1 das abgerechnet, 
was bei der Produktion jeweiliger Verordnung hergestellt wurde. Wird diese Option nicht eingesetzt, 
werden die Packungen von Trägerlösungen genauso wie die Wirkstoffe betrachtet, d.h.es wird laut dem obigen Parameter: 
geringster Preis/geringster Verwurf die beste Kombination von Packungen vorgeschlagen.

# Version 5.3.10.0 (öff. am 12.10.2023)
- [x] __#1591__ - In dem eigenem Patientenstamm kann die Option Einwilligung Datenweiterleitung aktiviert werden.
- [x] __#1638__ - In den Musterrezepturen wurde eine neue Option 'SOK für Par. 11' eingerichtet. Beim Taxieren nach Par. 11 (IK=30) wird das neue Feld 'SOK für Par.11', und beim Taxieren nach Par. 129a(IK=26) das alte Feld 'SOK' verwendet.
- [x] __#1642__
- [x] __#1665__
- [x] __#1712__ - Für die PZN 06460518 (=Arbeitspreis) soll das Preiskennzeichen automatisch in der Taxierung gesetzt werden: bei öff. Apotheken (APOTYP=30) soll das PreisKZ=74 und und bei KH-Apotheken (APOTYP=26) das Preiskz=76 automatisch gesetzt werden.
- [x] __#1672__ - In den Kassengruppen werden jetzt standardmäßig aktive Formeln angezeigt.
- [x] __#1702__ - Im Ext. Artikelstamm wurde die Fenstergröße von Kennzeichenhistorie optimiert.
- [x] __#1714__ - Export CSV - beim Speichern der Exportdatei wird jetzt standarmäßig eine neue Arbeitsmappe vorgeschlagen. Filename/Path ist selektierbar.
- [x] __#1717__ - Patientenstamm - Zuzahlungsbefreiung für alle Patienten - es wurde eine Abfrage eingebaut.
- [x] __#1735__ - ConnectX für Cato Schnittstelle- fehlende PatientenID (VersichertenNr.) Patientenzuordnung anhand Name und Geburtsdatum, falls PatientenID nicht vorhanden.

# Version 5.3.9.1 (öff. am 06.09.2023)
- [x] __#1656__
- [x] __#1671__ - Externer Artikelstamm - Modul Interaktionen wurde deaktiviert.
- [x] __#1657__ - Zyto-Schnittstelle (CATO)- es wurde ein neuer Filter: ArztID eingebaut.
- [x] __#1674__ - eRezept - Fehlermeldung nach Freigabe und Signieren eines eRezeptes wegen fehlendem Rezeptkommentar in Apofakt beim Taxieren des eRezeptes wurde korrigiert.
- [x] __#1675__ - e-Rezept - Freigabe/Signieren von PKV eRezepten in ApoFAKT wurde deaktiviert.
- [x] __#1682__ - Sortierung in Grid - es wurde EINE neue Funktion "Sortierung Zurücksetzen" (mit dem rechten Mausklick auf die erste Spalte/erste Zeile) eingerichtet.
- [x] __#1713__ - Es kann bei der Wirkstoffanpassung in der Zyto-Schnittstelle nach Kassengruppennamen gefiltert werden.

# Version 5.3.9 (öff. am 21.08.2023)
- [x] __#1634__ - Neues Rezept - Einwilligung Datenweiterleitung: Patientendaten aus dem elektronischen Rezept werden nicht mehr überschrieben.
- [x] __#1635__ - Zuzahlungsbefreiung wird aus der CATO XML-Datei über die ZYTO-SST mitübernommen.
- [x] __#1636__ - Übernahme von Patientendaten aus CATO xml Datei, wenn Pat.ID nicht vorhanden.
Für solche Fälle wird im ApoFAKT eine interne ApoFAKT-ID generiert.
Die ApoFAKT-ID startet ab den Wert 10000000, (kann auch Kundenindividuell angepasst werden). 
Die PatientenID wird automatisch nach dem Import der Herstellungsdatei in ApoFAKT generiert.
- [x] __#552__ - Taxierung - Musterrezeptur - Hauslisteartikel wurden mit einer Farbe hervorgehoben.
- [x] __#1507__ 
- [x] __#1549__ 
- [x] __#1508__ - Zyto-Schnittstelle - es wurden Korrekturen bei der PKV Stückelung (YERVOY, Docetaxel) vorgenommen.
- [x] __#955__ - eRezept - Zytostatikum: Dosierungshinweis aus der eVeordnung wird dargestellt.
- [x] __#1531__ - TaxChecker - Vertrag öffnen: Multiformel werden automatisch erstellt.
- [x] __#1538__ - FAM über Herstellungschnittstelle: Faktorberechnung wurde angepasst (5 Datensätze (Verordnungen) = Faktor 5).
- [x] __#1551__ 
- [x] __#1555__ 
- [x] __#1606__ - Fertigarzneimittel über CATO Zyto-Schnittstelle. 
Faktorfehler beim Taxieren von Fertigarzneimitteln mit mehreren Wirkstoffen (z.B. PHESGO) - 1800mg => 1. Pack.
Ab jetzt wird bei solchen Fertigarzneimitteln (mit mehr als 1 Wirkstoff) Faktor 1 gesetzt.
- [x] __#1560__ - Zyto-Schnittstelle - Tabelle mit den Komponenten: Spaltennamen ""Pack. Menge"" wurde in ""Pack. Menge laut ABDA"" umbenannt.
- [x] __#1577__ - eRezept: automatische Auswahl der ApoNr/IK, keine Korrektur möglich.
- [x] __#1584__ - eRezept: Apothekenstamm: Darstellung der Apotheken, die für das eRezept ausgeschlossen sind (NES-Ignore Spalte).
- [x] __#1590__ - eRezept: Verwaltungsmodul für die KIM-Adressen.
- [x] __#1593__ - eRezept: erst nach Klicken auf ""PZN Hinzuf."" wird die Verordnung hinzugefügt. Dadurch kann man jetzt die Kassengruppe vor der Taxierung anpassen.
- [x] __#1594__ - ApoCONNECT: @-Rezepte - Export Spalten.
- [x] __#1596__ - eRezept: neue Tabellen für die Zusatzattributen und Rezeptänderungen wurden eingerichtet.
- [x] __#1602__ - Optionen - Verbindung - GKV/PKV Rezepte werden nicht übertragen - die Beschreibung der Option wurde optimiert.
- [x] __#1614__ - eRezept - die Dosierung bei der Freitextverordnung wird dargestellt.
- [x] __#1616__ - Volltext-Suche in folgenden Modulen:
- Artikelstamm (Eigene Artikel - Name)
- Arztstamm (Name, IK, LANR, Strasse, PLZ, Ort, RefNr., RefNr.2, Indikationsnr., ExtArztID, ExtArztID2)
- Kassenstamm (Kassennummer, IK, Kassenname, PLZ, Ort)
- Kassengruppen (ID, Kassengruppenname, Suchbegriff)
- externe Patientenstammdaten (ID, Name, Versichertennummer, Vorname, PatientenID)
- Patientenstammdaten (Name, Vorname, Versichertennummer,Strasse, Ort, Land)
- [x] __#1618__ 
- [x] __#1619__ 
- [x] __#1620__ - eRezept - Zusatzattribute: 7 (Wirkstoffverordnung), 10 (einzeln importierte Fertigarzneimittel (§ 73 Abs. 3 AMG)) sowie 15 (Zuzahlungsbefreiung) wurden implementiert.
- [x] __#1607__ - eRezept: Zusatzattribut und Rezeptänderungen wurden in der Rezeptliste dargestellt.
- [x] __#1621__ - eRezept: UI Komponente für Rezeptanforderung in der Taxierungsmaske, Auswahl der KIM-Adresse für Empfänger.
- [x] __#1625__ - eRezept PKV - bei dem Taxierungsvorgang wird der Rezepttyp automatisch auf PKV umgestellt.
- [x] __#1486__ - eRezept - Inhalt der technischen Tabellen (Queue Tabellen für Rezeptanforderung und Rezeptabruf) wurde dargestellt.

---

# Version 5.3.8.4 (öff. am 24.07.2023)
- [x] __#1608__ - Warnung "fehlender Wirkstoff" in der Herstellungsschnittstelle wurde rausgenommen.
- [x] __#1609__ - Rezeptliste: Sortierung über die erste Spalte (Typ) wurde aktiviert.
- [x] __#1615__ - Taxierung von Hilfsmitteln: Fehlermeldung in der Rezeptliste: "'xxxxxxxxxx' is not a valid integer value" wurde korrigiert

# Version 5.3.8.3 (öff. am 14.07.2023)
- [x] __#1589__ - Rezeptliste - Leistungsverbesserung der SQL-Abfrage in Bezug auf die Anzeige von Informationen über Kassenabsetzungen

# Version 5.3.8.2 (öff. am 10.07.2023)
- [x] __#1561__ - Externe Patientendaten - Einwilligung der Datenweiterleitung Auswahl über ComboBox, farbige Darstellung.
- [x] __#1566__ - ZYTO-Schnittstelle - Suchfunktion nach Vornamen und Geburtsdatum.
- [x] __#1576__ - Tabelle HRS_MESSAGE - neuer Index auf ERezeptID wurde hinzugefügt
- [x] __#1581__ - Tabelle ERP_VERORDNUNG - neue Spalte ERP_TIMESTAMP wurde eingerichtet

# Version 5.3.8.1 (öff. am 28.06.2023)
- [x] __#1542__ - Beim Kopieren/Korrigieren von AMG-Rezepten wurde die Option "Formel verwenden" automatisch deaktiviert.
Dadurch wurde ein anderer Preis (eventuell auch MwSt.) berechnet.
Betroffen sind die ABDA-Artikel ohne Taxierungsformel auf Artikelebene.

# Version 5.3.8.0 (öff. am 15.06.2023)
- [x] __#1232__ - Externer Artikelstamm: die Felder im Reiter Allgemein wurden so erweitert, dass sich die neuen langen Artikeltypen mit den Artikelinformationen nicht mehr überlappern.
- [x] __#1245__ - Modul Neues Rezept und @Rezept: die Icons bei den PKV Rezepten wurden angepasst (blaue Rezepte).
- [x] __#1411__ - Taxierungformeln wurden um die neue Variable IMPFRAB (Impfstoffrabatt) erweitert.
- [x] __#1420__ - Das Modul ABDA Update Freischaltung wurde aus dem Programm entfernt.
- [x] __#1432__ - Modul Tax-Checker: der geöffnete Dateiname (Vertragsdatei) wird in der Kopfzeile angezeigt.
- [x] __#1433__ - Modul Tax-Checker: Zeilenmarkierungen (Farben) werden jetzt nur in dem Feld Beschreibung dargestellt. Die Formel-Prüfroutine wurde optimiert und nur nach Bedarf ausgeführt.
- [x] __#1448__ - Standardansichten/Benutzeransichten: PKV - Auswahlbox In allen Ansichten werden standardmäßig nur die GKV Rezepte dargestellt. Mit der Checkbox kann man auf die PKV Rezepte umswitchen.
- [x] __#1449__ - Rezeptkopiervorgang:
Bei einem Kopiervorgang wurde zur Zeit die Patient-Gebührenbefreiung im Patientenstamm geprüft.
Hat sich der Status in der Zwischenzeit geändert, wurde ein Hinweis dargestellt.
Dieser Vorgang hat aber wenig Sinn bei den Patienten aus dem Ext.-Artikelstamm. Aus diesem Grund wurde diese Prüfung deaktiviert.
- [x] __#1456__ - Zyto-Schnittstelle: Produkte mit der Einheit "μg" wurden zur Zeit nicht richtig umgerechnet. Das wurde jetzt angepasst, die Promille sollen ab jetzt korrekt berechnet werden.
- [x] __#1470__ - ZYTO-Schnittstelle/Berechtigungen Für das Modul ZYTO-Schnittstelle können jetzt pro Benutzer die Berechtigungen gesetzt werden (Open/Config/Delete/Split)
- [x] __#1471__ - Neues Rezept: jetzt kann man pro Rezept beim Verlauf Kommentare hinterlegen.
- [x] __#1473__ - TaxChecker: die SOK werden jetzt in der Liste nicht mehr als SOK (PZN), sondern als SOK-Variablen dargestellt.
- [x] __#1474__ - Zyto-Schnittstelle: Sortieren der Spalten wurde optimiert.
- [x] __#1477__ - Zyto-Schnittstellle: neue Spalte ZUBEREITUNGID (interne ApoFAKT-ID) wurde als ApoFAKTID Spalte in der Gridd eingebaut.
- [x] __#1480__ - TaxChecker: neues Feld APOTYP wurde eingebaut.
- [x] __#1481__ - TaxChecker: Fehler bei Zeilenmarkierung wurde korrigiert.
- [x] __#1487__ - Musterrezepturen: Spalte 'Verwurf' wurde in 'zzgl. Verwurf' umbenannt. Wird der Verwurf auf 'Ja' gesetzt, wird er beim Taxieren in der Rezeptur automatisch berechnet.
- [x] __#1488__ - Artikelstamm: Kopierfunktion wurde eingebaut. Man kann jetzt z.B. die Arbeitspreise schneller eingeben.
- [x] __#1489__ - Artikelstammdaten: Taxierungsformeln für eigene Artikel. Man kann für die eigenen Artikel (z.B Arbeitspreise) Taxierungsformeln hinterlegen. Diese Formeln werden beim Taxieren von Rezepturen mitberücksichtigt.
- [x] __#1502__ - Neues Rezept: ein Rundungsfehler bei der Formelberechnung wurde behoben.
- [x] __#1506__ - Zyto-Schnittstelle: bei dem Taxiervorgang wird die verwendete Musterrezeptur-ID anzeigt. Dadurch kann man besser sehen, welche Musterrezeptur automatisch ausgewählt wurde.
- [x] __#1509__ - Taxieren von Sprechstundenbedarf - Zuzahlung darf nicht berechnet werden. 
- [x] __#1510__ - Tax-Checker: Optimierung mit Variablen SOKVOLL SOKERM
- [x] __#1515__ - Zyto-Schnittstelle: Lila Markierung (gesperrter Datensatz) wird jetzt nur dann angezeigt, wenn Verwurfsabrechnung in der Konfiguration aktiviert ist.
- [x] __#1516__ - eRezept: Beim Taxieren von eRezept wird die KassenIK aus der eVerordnung ausgelesen und dem Kostenträger zugeordnet. Ist der Kostenträger zu einer Kassengruppe zugeordnet, wird die Gruppe automatich ausgewählt. Ist der Kostenträger zu keiner Kassengruppe zugeordnet, wird die Standard-Kassengruppe ausgewählt. 
- [x] __#1518__ - Externe Patienten: Übertragung von Patientendaten, es wurde eine Checkbox Patientendaten ans RZ nicht übertragen eingerichtet.
- [x] __#1519__ - Zyto-Schnittstelle: es wurde die Substitution bei den Fertigarzneimitteln aus der Schnittstelle (günstigste FAMs) eingerichtet.
- [x] __#1520__ - Ext.-Artikelstamm: es wurde bei der Berechnungsweise der Stoffmenge eine leere Zeile hinzugefügt, mithilfe deren die gesetzte Berechnungsweise rückgängig gemacht werden kann.
- [x] __#1524__ - Externe Patienten/Neues Rezept: bei den Patienten, die wegen Datenschutz nicht zugestimmt haben, ihre Patientendaten ans RZ zu übertragen, kommt ein Pop-up-Fenster.
- [x] __#1530__ - Neues Rezept: es wurden neue Taxierungsvariablen (SOK-Variablen), die bei den Multiformeln angewendet werden, eingebaut.
MWST_SOK - Mehrwertsteuersatz, der im SOK übermittelt wird, prozentual
SOKVOLL - ergibt 1, wenn SOK des Artikels mit vollem MWST, sonst 0
SOKERM - ergibt 1, wenn SOK des Artikels mit ermäßigtem MWST, sonst 0
SOKMS - ergibt 1, wenn SOK des Artikels mit MWST (voll oder erm.), sonst 0
SOKOHNE - ergibt1, wenn SOK des Artikels mit steuerfrei ist, sonst 0
