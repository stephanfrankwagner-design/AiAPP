# AI Hub - Installation & Nutzung

## 📱 Installation auf dem iPhone

### Schritt 1: Icons generieren
1. Öffne `create_icons.html` in einem Browser
2. Die Icons `icon-192.png` und `icon-512.png` werden automatisch heruntergeladen
3. Speichere beide Icons im selben Ordner wie die anderen Dateien

### Schritt 2: Dateien hosten
Du hast mehrere Möglichkeiten, die PWA zu hosten:

#### Option A: GitHub Pages (Empfohlen - Kostenlos)
1. Erstelle ein GitHub Repository
2. Lade alle Dateien hoch:
   - ai-hub.html
   - app.js
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
3. Aktiviere GitHub Pages in den Repository-Einstellungen
4. Deine App ist dann unter `https://[dein-username].github.io/[repo-name]/ai-hub.html` erreichbar

#### Option B: Netlify/Vercel (Kostenlos)
1. Registriere dich bei Netlify.com oder Vercel.com
2. Verbinde dein GitHub Repository oder lade die Dateien direkt hoch
3. Die App wird automatisch deployed

#### Option C: Eigener Webspace
1. Lade alle Dateien auf deinen Webspace hoch
2. Stelle sicher, dass HTTPS aktiviert ist (PWAs benötigen HTTPS)

### Schritt 3: App auf dem iPhone installieren
1. Öffne Safari auf deinem iPhone
2. Navigiere zu deiner gehosteten URL
3. Tippe auf das Teilen-Symbol (⬆️)
4. Scrolle nach unten und wähle "Zum Home-Bildschirm"
5. Benenne die App (z.B. "AI Hub") und tippe auf "Hinzufügen"

Die App erscheint jetzt als Icon auf deinem Home-Bildschirm! 🎉

## 🔑 API-Schlüssel einrichten

### ChatGPT (OpenAI)
1. Gehe zu https://platform.openai.com/api-keys
2. Melde dich an oder erstelle einen Account
3. Klicke auf "Create new secret key"
4. Kopiere den Schlüssel (beginnt mit `sk-...`)
5. In der App: Einstellungen ⚙️ → ChatGPT API Key einfügen

**Kosten:** Pay-as-you-go, ca. $0.002-0.03 pro 1000 Tokens
**Empfehlung:** Setze ein monatliches Limit in den OpenAI-Einstellungen

### Claude (Anthropic)
1. Gehe zu https://console.anthropic.com/settings/keys
2. Melde dich an oder erstelle einen Account
3. Klicke auf "Create Key"
4. Kopiere den Schlüssel (beginnt mit `sk-ant-...`)
5. In der App: Einstellungen ⚙️ → Claude API Key einfügen

**Kosten:** Pay-as-you-go, ca. $0.003-0.015 pro 1000 Tokens
**Empfehlung:** Starte mit einem niedrigen Credit-Limit

### Gemini (Google)
1. Gehe zu https://makersuite.google.com/app/apikey
2. Melde dich mit deinem Google-Account an
3. Klicke auf "Create API Key"
4. Kopiere den Schlüssel (beginnt mit `AIza...`)
5. In der App: Einstellungen ⚙️ → Gemini API Key einfügen

**Kosten:** Kostenlose Stufe verfügbar mit Limits
**Empfehlung:** Ideal zum Testen ohne Kosten

## 📝 Features

### Chat-Funktionen
- **Drei AI-Services in einer App:** Wechsle nahtlos zwischen ChatGPT, Claude und Gemini
- **Gespräche bleiben erhalten:** Alle Chats werden lokal gespeichert
- **Enter zum Senden:** Shift+Enter für neue Zeile
- **Offline-fähig:** App funktioniert auch ohne Internet (außer API-Calls)

### Notizbuch
- **Schnelle Notizen:** Erstelle und bearbeite Notizen direkt in der App
- **Lokale Speicherung:** Alle Notizen bleiben auf deinem Gerät
- **Zeitstempel:** Automatische Sortierung nach letzter Bearbeitung
- **Suchfunktion:** Durch Notizen blättern

## 🔒 Datenschutz & Sicherheit

- **Lokale Speicherung:** API-Schlüssel und Daten werden nur in deinem Browser gespeichert
- **Keine Weitergabe:** Deine Daten werden nicht an Dritte weitergegeben
- **DSGVO-konform:** Keine Cookies, keine Tracking-Tools
- **Du hast die Kontrolle:** Alle Daten können jederzeit gelöscht werden (Browser-Cache leeren)

## 💡 Tipps

### API-Kosten minimieren
1. Nutze Gemini für einfache Anfragen (kostenlos)
2. Claude für mittlere Komplexität
3. ChatGPT GPT-4 für komplexe Aufgaben
4. Setze Limits in den jeweiligen API-Dashboards

### Beste Nutzung
- **Morgens:** Gemini für schnelle Recherchen
- **Tagsüber:** Claude für geschäftliche Kommunikation
- **Abends:** ChatGPT für kreative Projekte
- **Notizen:** Ideen sofort festhalten, später mit AI ausarbeiten

### Troubleshooting
- **App lädt nicht:** Cache leeren und neu installieren
- **API-Fehler:** Schlüssel prüfen, Credits/Limits kontrollieren
- **Nachrichten verschwinden:** localStorage nicht gelöscht? Browser-Einstellungen prüfen

## 🆘 Support

Bei Problemen oder Fragen:
1. Prüfe die API-Status-Indikatoren in den Einstellungen (grün = verbunden)
2. Teste die API-Schlüssel direkt auf den jeweiligen Plattformen
3. Browser-Console öffnen (Safari → Entwickler → Console) für Fehlermeldungen

## 🔄 Updates

Die App aktualisiert sich automatisch, wenn du neue Versionen auf deinen Webspace hochlädst. Der Service Worker cached die App für Offline-Nutzung.

Um den Cache zu leeren:
1. Öffne die App in Safari
2. Safari-Einstellungen → Erweitert → Website-Daten
3. Finde deine Domain und lösche die Daten

## 📊 Dateistruktur

```
ai-hub/
├── ai-hub.html       # Haupt-HTML-Datei
├── app.js            # JavaScript-Logik
├── manifest.json     # PWA-Konfiguration
├── sw.js             # Service Worker
├── icon-192.png      # App-Icon (klein)
├── icon-512.png      # App-Icon (groß)
└── README.md         # Diese Datei
```

## 🎯 Nächste Schritte

1. ✅ Icons generieren
2. ✅ Dateien hosten (GitHub Pages empfohlen)
3. ✅ App auf iPhone installieren
4. ✅ API-Schlüssel einrichten
5. 🚀 Loslegen!

Viel Erfolg mit deinem AI Hub! 🤖
