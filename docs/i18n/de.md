# Gilbert Obfuscator

<div align="center">

<img src="../banner.svg" alt="Gilbert Obfuscator" width="100%" />

**Ein Bild bis zur Unkenntlichkeit verwürfeln – und lokal mit einem Klick wiederherstellen.**
Gilbert-Raumfüllkurve · einzelne HTML-Datei · 1–100 Runden · Auto-Decode · Screenshot-Decode · keine Netzwerkanfragen

[![License](https://img.shields.io/badge/license-MIT-FFC53D)](../../LICENSE)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](../ALGORITHM.md)

**Sprachen:**
[简体中文](../../README.md) · [English](../../README.en.md) · [日本語](../../README.ja.md) · [한국어](../../README.ko.md) ·
[Deutsch](de.md) · [Français](fr.md) · [Español](es.md) · [Português](pt.md) · [Русский](ru.md) · [العربية](ar.md)

[App öffnen](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [Projektseite](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [English manual](../USAGE.en.md) · [Algorithmus](../ALGORITHM.md)

</div>

---

## Was ist das

Ein **einzelne HTML-Datei, vollständig lokales** Werkzeug zum Verwürfeln und Wiederherstellen von Bildern.

- Flacht die 2D-Pixel mit einer **Gilbert-Raumfüllkurve** zu einer 1D-Folge ab und verschiebt sie um einen festen Schritt – das Bild wirkt zerstört, ist aber **pixelgenau umkehrbar**, ohne Passwort und ohne Netzwerk
- Verwürfeln und Wiederherstellen sind strikt invers und lassen sich **1–100-mal** stapeln: k-mal verwürfeln → k-mal wiederherstellen → byteidentisches Original
- Gleicher Algorithmus wie [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/): bei gleicher Größe und ohne Neukomprimierung sind die Ergebnisse **byteidentisch und gegenseitig dekodierbar**
- **Auto-Decode**: bewertet 201 Kandidaten (Original + 1–100 × verwürfeln + 1–100 × wiederherstellen) nach Schärfe und liefert das klarste Ergebnis
- **Screenshot-Decode**: findet den verwürfelten Block in einem Screenshot (schwarze Ränder, Text, Buttons werden ignoriert), schneidet ihn in Originalpixeln zu (keine Skalierung) und dekodiert
- **Keine Abhängigkeiten, keine Netzwerkanfragen**: das gesamte Werkzeug ist eine HTML-Datei

## Funktionen

| Modul | Fähigkeit |
|---|---|
| Automodus | Kette 1 → 100 (verwürfeln) und 1 → 100 (wiederherstellen), 200 Miniaturansichten; der 100. Rückwärtsschritt stellt 100 % her |
| Auto-Decode | 201 Kandidaten, sortiert nach Schärfe (MAD) |
| Screenshot-Decode | Block finden → in Originalpixeln zuschneiden (keine Skalierung) → 1–100 Runden → ±1/±2-px-Kantennachjustierung |
| Einzelmodus | Manuell N-mal verwürfeln / N-mal wiederherstellen (N = 1–100) |
| Eingabe | Drag & Drop, Dateiauswahl, Strg+V; PNG / JPG / WebP |
| Ausgabe | Verlustfreies PNG: Einzelbild, bestes Ergebnis, zugeschnittener Block, 4-spaltige Übersicht |
| Datenschutz | Eine Datei, keine Abhängigkeiten, CSP blockiert jede Verbindung; Bilder verlassen das Gerät nie |

## Schnellstart

1. <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html> öffnen oder das Repository klonen und `index.html` doppelklicken (kein Server, kein Build, kein Internet).
2. Bild hineinziehen (oder Screenshot mit Strg+V einfügen).
3. Aktion wählen: **Automodus** / **Auto-Decode** / **Screenshot-Decode** / **Einzelmodus**.

> Standard ist „Original (keine Skalierung)“; nur bei manueller Wahl von 512 / 768 / 1024 wird verkleinert.

## Algorithmus (identisch zu xiaofanqiehunxiao.com)

```
u    = Besuchsreihenfolge der Gilbert-Raumfüllkurve (verallgemeinerte Hilbert-Kurve, Länge N = W × H)
L    = round((√5 − 1) / 2 × N)          # Goldener-Schnitt-Schritt ≈ 0,618 × N
verwürfeln:      dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
wiederherstellen: dst[u[s]] ← src[u[(s + L) mod N]]        # Rückwärtsschritt
```

- Kein Passwort, keine Parameter; jede Runde = Verschiebung um L auf der Kurvenfolge
- Pixelgenau invers: k-mal verwürfeln → k-mal wiederherstellen → byteidentisch (für k = 1…100 geprüft)
- Hinweis: Ein Gilbert-Block ist ein *verschobenes Bild*, kein Rauschen – Nachbarschaften bleiben erhalten; daher MAD als Schärfemaß und Dekodier-Prüfung statt Hochfrequenz-Heuristik

## Schärfemaß (MAD)

- MAD = mittlere absolute RGB-Differenz horizontal/vertikal benachbarter Pixel (0–255)
- Schärfewert = 100 × (1 − MAD / 255)
- Blöcke > 250 000 Pixel werden mit Schritt 2 abgetastet (beide Seiten gleich)
- Auto-Decode sortiert die 201 Kandidaten absteigend; Differenz ≤ 0,01 gilt als „gleichauf“

## Screenshot-Decode

1. Hintergrundfarbe = Kanal-Median der Stichproben an den vier Rändern
2. Vordergrundmaske = |Δr| + |Δg| + |Δb| > 36
3. Zeilenprojektion bei 0,35 × Spitze geteilt → Spaltenprojektion je Zeilenband → Kandidatenrechtecke (Top 6 nach Fläche + ganzes Bild als Rückfall)
4. Jeder Kandidat wird **in Originalpixeln zugeschnitten (keine Skalierung)** und mit 1–100 Runden getestet; niedrigster MAD gewinnt
5. Erfolg: k ≥ 1 und MAD ≤ 70 und ≤ 80 % des Ausgangs-MAD
6. Sonst ±1/±2-px-Nachjustierung der Kanten des besten Kandidaten

## Kompatibilität & Grenzen

| Fall | Ergebnis |
|---|---|
| Verwürfeltes Bild in Originalgröße (verlustfreies PNG) | ✅ 100 % wiederhergestellt |
| Ausgabe von xiaofanqiehunxiao.com in gleicher Größe | ✅ gegenseitig dekodierbar (dort JPEG 0,95 – leichte Farbabweichung möglich) |
| Durch WeChat/Plattform komprimiert oder skaliert (inkl. Screenshots einer verkleinerten Vorschau) | ❌ Pixelzuordnung zerstört, nicht umkehrbar |
| Screenshot mit Rändern/Text/Buttons, Block 1:1 Pixel | ✅ automatischer Zuschnitt + Dekodierung |
| Text klebt am Bild, unruhiger Hintergrund | ⚠️ Ortung kann fehlschlagen (Hinweis in der Oberfläche) |
| Sehr große Bilder (standardmäßig keine Skalierung) | ⚠️ funktioniert, aber langsamer; ggf. Grenze 1024 wählen |

## Datenschutz & Offline

- **Eine Datei, keine Abhängigkeiten**: kein CDN, keine Webfonts, keine Analyse
- CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'`
- Prüfung: 0 externe http(s)-Verweise; kein fetch / XHR / WebSocket / sendBeacon

## Autor & Lizenz

**Made by Banana (宋沅鸿)** · GitHub: <https://github.com/Songyuanhong-nnn> · Projektseite: <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>

MIT License, siehe [LICENSE](../../LICENSE).
