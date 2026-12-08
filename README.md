# CoasterCraft 2D: Achterbahn-Konstrukteur

Ein Browser-Spiel zum Bauen und Fahren eigener Achterbahnen, mit echter Physik.

**Live spielen:** https://thebrina91.github.io/achterbahn/

## Idee
Achterbahnen selbst entwerfen und sofort sehen, ob sie funktionieren.

## Ziel und Ergebnis
Physik spürbar machen: Schwerkraft, Reibung und G-Kräfte entscheiden, ob der Zug ankommt. Ergebnis: ein Baukasten mit Testfahrt, Bewertung und 4 fertigen Beispielbahnen.

## Was drin ist
- **Freies Bauen:** Schienenpunkte setzen, weiche Kurven, fertige Bauteile (Looping, Hügel, Steilabfahrt), Raster, Rückgängig/Wiederholen
- **Schienen-Typen:** normale Schiene, Kettenlift, Katapult-Start, Bremsen, Rundkurs
- **Physik:** Schwerkraft, Reibung, Luftwiderstand, G-Kräfte, Airtime, Entgleisen am offenen Ende
- **Fahrgäste** mit Gesichtsausdrücken, die auf die Fahrt reagieren
- **Bewertung:** Spaß, Intensität, Übelkeit
- **Töne** direkt im Browser erzeugt (Rollen, Kettenlift, Bremsen, Jubel)
- **Kamera:** Zug verfolgen, Mitfahren, freie Kamera; Tag, Sonnenuntergang, Nacht
- **4 Vorlagen:** Alpen-Blitz, Looping-Monster, Hypersonic, Familien-Raupe
- **Export/Import** eigener Bahnen als `.json`

## Steuerung
| Taste | Aktion |
| :--- | :--- |
| Leertaste | Testfahrt starten / anhalten |
| R | Zug zurück zum Start |
| B | Bau- oder Fahrmodus |
| C | Kamera wechseln |
| Strg + Z / Strg + Y | Rückgängig / Wiederholen |
| Entf | Schienenpunkt löschen |
| M | Ton an / aus |
| Rechte Maustaste | Kamera verschieben |
| Mausrad | Zoomen |

## Lokal starten (optional)
1. `index.html` im Browser öffnen, oder unter Windows `start.bat` doppelklicken.
2. Alternativ: `npm start` und dann `http://localhost:3000` öffnen.

## Technik
HTML, CSS und JavaScript (Ordner `js`), Töne über die Web Audio API. Optionaler kleiner Node-Server (`server.js`).

## Mit KI erstellt
Idee und Konzept sind von mir. Umgesetzt habe ich das Spiel mit **Google Antigravity** (KI-Entwicklungsumgebung). Getestet und angepasst habe ich es selbst.

## Datenschutz
- Keine Cookies, kein Tracking, keine Werbung, keine Anmeldung.
- Keine Verbindung zu fremden Servern: Schriften und Code liegen direkt im Projekt.
- Gespeicherte Bahnen liegen nur in deinem eigenen Browser (localStorage) und werden nirgendwohin gesendet.
- Die Seite wird über GitHub Pages bereitgestellt. Beim Aufruf verarbeitet GitHub technisch nötige Daten wie die IP-Adresse. Details: [GitHub-Datenschutzerklärung](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).

## Urheberrecht
Alle Grafiken und Töne werden im Code erzeugt. Es werden keine fremden Bilder, Musikstücke, Logos oder Schriften ohne passende Lizenz verwendet. Die Schriften stehen unter der SIL Open Font License.
Die Bahn-Namen und Figuren sind frei erfunden. Es besteht keine Verbindung zu echten Freizeitparks oder anderen Achterbahn-Spielen.

## Mitwirkende
- Sabrina Preuß (@TheBrina91): Idee, fachliche Anforderungen, Umsetzung
- dvrkstvr (@dvrkstvr): Mitwirkung, darf das Projekt bearbeiten und weiterentwickeln

## Lizenz
© 2026 Sabrina Preuß und dvrkstvr. Alle Rechte vorbehalten. Ansehen und Testen sind erlaubt, Bearbeiten nur für die Mitwirkenden, alles andere nur mit Zustimmung. Details in der Datei [LICENSE](LICENSE).
