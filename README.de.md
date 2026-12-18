# human-readable-reports

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Português](README.pt-BR.md) | **Deutsch** | [Français](README.fr.md)

**Dein Coding-Agent schreibt Berichte, die technisch stimmen und trotzdem unlesbar sind.** Jargon-Wände, `file:line`-Listen, Stichpunkte im Telegrammstil, erfundene Begriffe. Das Team hört auf zu lesen. Dieser Skill behebt das: tiefer Inhalt, leicht zu lesen.

---

## Das Problem (du bildest dir das nicht ein)

„KI-Geschwätzigkeit“ und „AI Slop“ sind inzwischen gängige Klagen: LLMs werden darauf trainiert, lange, gründliche und abgesicherte Antworten zu schreiben, also haben ihre Berichte standardmäßig eine Form, die nur der andere Agent des Autors mögen würde. Wenn das Dokument unlesbar ist, **wird der Mensch zum Engpass.**

## Die Lösung auf einen Blick

> **Vorher** — was ein Agent standardmäßig schreibt:
> ```
> parseInput() ist O(n²) wegen verschachteltem Scan (utils.js:88);
> Latenz wächst quadratisch mit der Listengröße → UI ruckelt bei großen Mengen.
> ```
>
> **Nachher** — derselbe Befund, mit diesem Skill:
> > **Die Eingabeverarbeitung wird langsamer, je länger die Liste wird.**
> > Sie liest für jeden Eintrag die ganze Liste neu, deshalb ruckelt der
> > Bildschirm bei einer langen Liste.
> > *(Stelle im Code in den Anmerkungen unten)*

Dieselben Fakten. Nur eins davon liest dein Team wirklich.

Einen ganzen Bericht in beiden Fassungen, mit der Regel hinter jeder Änderung, findest du unter
[`examples/`](./examples/): ein Bericht über einen wackeligen CI-Test, vorher und nachher (auf Englisch).

## Die 14 Regeln

1. **Leser zuerst** — leg vor dem Schreiben fest, wer liest; standardmäßig eine Junior-Entwicklerin, die nicht dabei war.
2. **Kernaussage zuerst** — jeder Abschnitt beginnt mit dem Ergebnis in einem einfachen Satz.
3. **Konkret vor abstrakt** — ein anschauliches Bild für einen neuen Begriff; der tatsächliche Ablauf für eine Ursache oder Änderung.
4. **Ganze Sätze**, keine Bruchstücke — Stichpunkte für gleichrangige Punkte, Sätze für Ursache und Wirkung.
5. **Jargon erklären oder streichen** — keine unerklärten Formeln, keine erfundenen Begriffe.
6. **Belege nach hinten** — kein `file:line` im Fließtext; das gehört in Endnoten.
7. **Tabellenzellen lesen sich wie Wortgruppen**, nicht wie Code.
8. **Füllstoff streichen** — kein Räuspern, keine unnötigen Vorbehalte, kein Aufblähen.
9. **Schrittweise aufdecken** — Tiefe hinter aufklappbaren Abschnitten verstecken.
10. **Ton: Kollegin, nicht Vorlesung.**
11. **Zahlen passen zu den Belegen** — nichts Ungemessenes, keine Aussage stärker als die Daten.
12. **Hygiene für geteilte Dokumente** — keine Deko und keine Emojis; das Format der letzten Version übernehmen.
13. **Artikel und Vorträge** dürfen mit einer Szene beginnen, aber nie die Erfahrung des Autors erfinden.
14. **Maßgebliche Dokumente nennen nur den endgültigen Entwurf** — keine Ticketnummern, Querverweise oder Änderungshistorie; die gehören in die Commit-Nachricht.

Die vollständigen Regeln, die Checkliste und die Grenze „wann du ihn NICHT nutzt“ stehen in [`SKILL.md`](./SKILL.md) (auf Englisch).

> Dieses README folgt seinen eigenen Regeln. Das ist die Demo.

## Wann du ihn NICHT nutzt

Schreibst du eine **Spezifikation oder einen Plan, den ein Agent Schritt für Schritt ausführt**? Dann
geht Genauigkeit vor Einfachheit: Lass exakte `file:line`, Signaturen und Code im Text stehen. Dieser
Skill ist für den Bericht, *den ein Mensch liest*.

## Mitwirken

Issues und PRs sind willkommen, besonders bessere Vorher/Nachher-Beispiele und Regeln, die
Fehlermuster erwischen, die hier noch fehlen.

## Unterstützung

Wenn dir dieser Skill Zeit spart, kannst du mir [einen Kaffee spendieren](https://ko-fi.com/riversound) — das hilft, das Projekt am Laufen zu halten. Danke!

## Lizenz

MIT — siehe [`LICENSE`](./LICENSE).
