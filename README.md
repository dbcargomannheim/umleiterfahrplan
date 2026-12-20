# Umleiterfahrplan

Programm zur Erstellung von Fahrplänen für Umleitungen aus einer Fplo
(Fahrplanmitteilung der DB) und den zugehörigen Buchfahrplänen (Ersatzfahrpläne).

Das Programm liest die Fplo aus, ermittelt die benötigten Buchfahrplan-Seiten
und erstellt daraus ein neues PDF. Die Fplo steht als Deckblatt vorne.

## Funktionsweise

1. Die Fplo wird als PDF eingelesen (Textebene erforderlich, kein Scan).
2. Zugnummer, Produktkennung und die Liste (Buchfahrplan, Seite) werden extrahiert.
3. Für jeden Eintrag wird die Seite aus dem passenden Buchfahrplan-PDF übernommen.
4. Das Ergebnis wird als `ausgabe/Fahrplan_<Zugnummer>_<Datum>.pdf` gespeichert.

Alle Ersatzfahrpläne nutzen den Seitenversatz `PAGE_OFFSET = 1`
(PDF-Seite = aufgedruckte Seite + 1).

## Installation

```bash
git clone https://github.com/DEIN-NUTZER/Umleiterfahrplan.git
cd Umleiterfahrplan
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Ordnerstruktur (lokal)

```
Umleiterfahrplan/
├── fplo_produktion.py
├── buchfahrplaene/      # 4-stellige Buchfahrpläne, z. B. 5915.pdf (nicht im Repo)
├── fplo/                # Eingehende Fplos (nicht im Repo)
└── ausgabe/             # Erstellte Fahrpläne (nicht im Repo)
```

## Aufruf (Kommandozeile)

```bash
python fplo_produktion.py fplo/20261219_5_67717_FFO00__0.pdf
```

## Webversion (in Planung)

Geplant ist eine Weboberfläche mit Fplo-Upload, Login über Firebase
Authentication und Abruf der Buchfahrpläne aus Firebase Storage.
Die Buchfahrpläne werden dabei nicht öffentlich zugänglich abgelegt.

## Zugangsdaten und Datenschutz

- Buchfahrpläne, Fplos und erzeugte Fahrpläne sind betriebsintern und gehören
  nicht ins Repository (siehe `.gitignore`).
- Service-Account-Schlüssel werden niemals committet. Lokal über
  `GOOGLE_APPLICATION_CREDENTIALS` in der `.env` angeben, im Hosting über
  Secrets oder Umgebungsvariablen.
- Vor einer öffentlichen Bereitstellung ist die Freigabe durch Datenschutz
  bzw. Konzern-IT einzuholen.

## Grenzen

- Die Zeilenerkennung setzt Tabellen mit `│` oder `|` als Trennzeichen voraus.
- Die Erkennung wurde mit einer Beispiel-Fplo geprüft. Andere Layouts
  müssen gegen echte Fploys getestet werden.
- Ein Ergebnis ersetzt nicht die Prüfung durch den Lokführer. Papierfahrplan
  bzw. bisheriges Verfahren bleibt als Fallback bestehen.

## Lizenz

Intern, nicht zur Weitergabe bestimmt.
