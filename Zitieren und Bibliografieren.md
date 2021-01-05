# Zitieren und Bibliografieren

## Inhaltsverzeichnis

- [Verwalten der Quellen](#Verwalten-der-Quellen)
- [Bibliografieren: Benötige Angaben](#Bibliografieren:-Benötige-Angaben)
    - [`article`: `journal` vs `journaltitle`](#`article`:-`journal`-vs-`journaltitle`)
- [Fußnoten einfügen](#Fußnoten-einfügen)
- [Weitere Infos](#Weitere_Infos)
- [Anmerkungen](#Anmerkungen)

## Verwalten der Quellen

Quellen werden mithilfe von `.bib`-Dateien verwaltet.
Dabei handelt es sich um Textdateien, die manuell per Hand oder mit einer grafischen Oberfläche
wie [JabRef](https://www.jabref.org/) bearbeitet werden.
Der Vorteil: Man muss sich nicht um die Reihenfolge der einzelnen Einträge im Quellenverzeichnis kümmern.

Die BibTeX-Dateien werden mit `\addbibresource{pfad/zur/datei.bib}` in der Präambel eingebunden.

Auf `\bibliography` sollte gemäß biblatex-Handbuch verzichtet werden!

## Bibliografieren: Benötige Angaben

Es gibt unterschiedliche Arten von Quellen, die auch entsprechend unterschiedlich zitiert werden müssen.
Diese wurden wie folgt in `LaTeX` umgesetzt:

* Monographien → `@book`
* Sammelwerkbeiträge → `@incollection`
* Zeitschriftenartikel → `@article`
* Internetquellen → `@online`
* Öffentliche betriebliche Quellen → `@report`

Jeder Eintrag erhält einen "Primärschlüssel", der zur Referenzierung im Text dient.
Damit die Einträge richtig generiert werden können, müssen folgende Angaben gegeben sein.

Eintrag|`@book`|`@incollection`|`@article`|`@online`|`@report`
-|-|-|-|-|-
`author`|✓|✓|✓|✓|✓
`year`|(✓)|(✓)|(✓)|(✓)|(✓)
`title`|✓|✓|✓|✓|✓
`publisher`|✓|✓
`edition`|(✓)|-
`pages`||✓|✓
`editor`||✓
`booktitle`||✓
`journal` bzw. `journaltitle`|||✓
`number`|||✓
`volume`|||(✓)
`url`||||✓
`urldate`||||(✓)

* `author`: Die Verfasser des Textes. Format: `Vorname Nachname` (oder `Nachname, Vorname`). Verfasser, die genau so ausgegeben werden sollen, weil beispielsweise der Name eines Betriebs aus mehreren Wörtern besteht, werden mit `{}` oder `""` eingerahmt. Mehrere Personen werden mit `and` abgetrennt. Auch wenn die GPO Quellen ohne Verfasser erlaubt (o.V.), wird die Angabe hier zwingend benötigt.<sup>[1](#footnote-1)</sup>
* `year`: Veröffentlichungsjahr. Bei einer fehlenden Angabe wird `o.J.` bzw. `n.d.` ergänzt.
* `title`: Name der Publikation
* `publisher` Name des Verlags
* `edition`: (Nummer der) Auflage. Sollte die Auflage fehlen, wird sie standardmäßig mit 1 (1st edition bzw. 1. Auflage) aufgefüllt.
* `pages`: Seiten, auf denen die Quelle steht
* `editor`: Name der Herausgeber. Angabe erfolgt analog zu `author`.
* `booktitle`: Name des Sammelwerkes
* `journal` bzw. `journaltitle`: Name der Zeitschrift
* `number`: Heftnummer/Ausgabe der Zeitschrift
* `volume`: Jahrgang der Zeitschrift. Sollte die Angabe fehlen, wird gemäß GPO `o.Jg.` geschrieben – Auch in der englischen Variante!
* `url`: Link zur Internetseite
* `urldate`: Datum, an dem die Seite aufgerufen wurde. Falls das Feld fehlt, wird `\today` verwendet. Format yyyy-mm-dd

Sollten notwendige Angaben in der Datenbank fehlen, wird dies gekennzeichnet, damit es nicht vergessen wird.
In Klammern hinterlegte Angaben sind optional und werden jeweils wie oben beschrieben gefüllt.

Derzeitig sind Links nicht klickbar.

Darüberhinaus haben alle Quellen das Feld `notes`, welches nicht angezeigt wird, um ggf. Anmerkungen zur Quelle zu hinterlegen.

### `article`: `journal` vs `journaltitle`

Den Namen der Zeitschrift kann man auf zwei Arten eintragen: `journal` und `journaltitle`. Dies hat – soweit ich richtig verstehe – historische Gründe.
Wenn beides vorhanden ist, wird `journaltitle` bevorzugt.
In den Einstellungen von JabRef kann eingestellt werden, welcher Eintrag angezeigt werden soll
(`Options` > `Preferences` > `General` > `Default library mode`; `BibTeX` für `journaltitle` bzw. `biblatex` für `journal`).
Ich empfehle stark, bei einer Einstellung zu bleiben.

## Fußnoten einfügen

Fußnoten werden im Text mit `\hswcite{key_in_bib}` gesetzt. Zudem besteht die Möglichkeit, `\hswcite[42]{key_in_bib}` für das Zitieren der Seite 42 und mit `\hswcite[Vgl.][42]{key_in_bib}` wird das Ganze um ein "Vgl." ergänzt. "Vgl. hierzu und im Folgenden" wird mit `\VglFlg` abgekürzt.

Möchte man mehrere Quellen in einer Fußnote zitieren, wird `\hswcites[Vgl.][420]{quelleA}[69]{quelle}` verwendet. Dies resultiert dann in `Vgl. AutorA (2015), S. 420; AutorB (2015), S. 69.`

Für Bilder benötigt man aufgrunde einer Eigenheit von LaTeX einen eigenen Befehl `\hswfncite` und `\hswfncites`. Die Syntax ist analog zu oben.
Dies plaziert man nach der Umgebung, die das Bild enthält. Für mehr Info, siehe die dazugehörige Wikiseite.

## Weitere Infos

1. Biblatex-Benutzerhandbuch

## Anmerkungen

1. <a name="footnote-1"></a>Man kann weiterhin den Verfasser selbst o.V. nennen, falls es sein muss.
