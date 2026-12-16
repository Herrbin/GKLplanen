# GKL Chemie NRW – Fortbildungs-Webseite (Konstruktionsmodell)

Dieses Repository enthält die interaktive, farbcodierte **2-Dimensionen-Aufgabenmatrix** für Gleichwertige komplexe Leistungsnachweise (GKL) im Fach Chemie der gymnasialen Oberstufe in NRW (ab EF 2027/28).

## Ordnerstruktur

```text
├── index.html                                                # Interaktive Fortbildungs-Webseite
├── README.md                                                 # Diese Anleitung
└── materialien/
    ├── GKL_Chemie_Q1_Redox_Flow_Kompakt_90_10_Min-v3.docx    # Fertiges Prüfungspaket (All-Iron-Zelle)
    ├── Schaltskizze_All_Iron_Redox_Flow.png                  # Saubere Schaltskizze separat
    └── README_Dateien_austauschen.txt                        # Kurz-Hinweis
```

## 1. Webseite kostenlos auf GitHub Pages veröffentlichen (2 Minuten)

1. Erstelle auf [github.com](https://github.com) ein neues, öffentliches Repository (z. B. `gkl-chemie-nrw`).
2. Klicke auf **Add file → Upload files** und ziehe alle entpackten Dateien und den Ordner `materialien/` hinein. Klicke unten auf **Commit changes**.
3. Gehe im Repository auf **Settings → Pages** (linke Seitenleiste).
4. Wähle unter **Build and deployment → Branch** den Branch `main` (Ordner `/ (root)`) und klicke auf **Save**.
5. Nach ca. 1–2 Minuten ist deine Fortbildungs-Webseite unter `https://<dein-benutzername>.github.io/gkl-chemie-nrw/` live erreichbar.

## 2. Dateien und Links jederzeit frei austauschen

* **Word-Datei ersetzen (gleicher Name):** Lade im Ordner `materialien/` einfach eine neue `.docx`-Datei mit demselben Namen hoch – der Download-Button auf der Webseite aktualisiert sich automatisch.
* **Neuen Dateinamen oder Link eintragen:** Öffne `index.html` direkt auf GitHub (Stift-Symbol *Edit this file*), scrolle zum Bereich `const AUFGABEN = [` und ändere dort einfach den Eintrag `url:` (entweder `"./materialien/deine_datei.docx"` bei `quelleTyp: "file"` oder eine Web-URL bei `quelleTyp: "link"`).
