# SP Football Life 2027 (Lutris) – Sider Auto-Close Fix

Wenn **SP Football Life 27** unter Linux über **Lutris** gestartet wird, bleibt der Hintergrundprozess `sider.exe` nach dem Beenden des Spiels oft im Wine-Prefix aktiv. Dadurch erkennt Lutris nicht, dass das Spiel geschlossen wurde (der Button bleibt auf „Stopp“ stehen).

Dieses kleine Batch-Skript startet den gewohnten Launcher (`FL 2027 start.exe`) und beendet `sider.exe` automatisch, sobald das Spiel geschlossen wird.

---

## Einrichtung

### 1. Startskript (`start_fl27.bat`) erstellen
Erstelle im Hauptverzeichnis deiner SP Football Life 27-Installation (dort, wo auch `FL 2027 start.exe` liegt) eine Datei namens **`start_fl27.bat`** mit folgendem Inhalt:

```bat
@echo off
cd /d "%~dp0"
start /wait "" "FL 2027 start.exe"
timeout /t 2 /nobreak >nul
taskkill /f /im sider.exe
```

*(Hinweis: Durch `cd /d "%~dp0"` wechselt das Skript automatisch in das Verzeichnis, in dem die `.bat`-Datei liegt – unabhängig davon, wo das Spiel installiert ist.)*

#### Optional: Per Terminal erstellen
Öffne ein Terminal im Hauptordner deines Spiels und führe folgenden Befehl aus:

```bash
cat << 'EOF' > start_fl27.bat
@echo off
cd /d "%~dp0"
start /wait "" "FL 2027 start.exe"
timeout /t 2 /nobreak >nul
taskkill /f /im sider.exe
EOF
```

---

### 2. Lutris konfigurieren
1. Öffne **Lutris** und klicke mit der rechten Maustaste auf **SP Football Life 2027** → **Konfigurieren**.
2. Wechsle in den Reiter **Spieloptionen**.
3. Ändere die **Ausführbare Datei** auf die neu erstellte **`start_fl27.bat`** im Spielverzeichnis.
4. Stelle sicher, dass **Arbeitsverzeichnis** auf das Hauptverzeichnis des Spiels und **Wine-Prefix** auf deinen Lutris-Prefix-Ordner zeigt.
5. Klicke auf **Speichern**.

---

## Funktionsweise
1. `FL 2027 start.exe` wird wie gewohnt gestartet und lädt Sider sowie das Spiel.
2. `start /wait` pausiert das Skript, bis das Spiel beendet wird.
3. `taskkill /f /im sider.exe` schließt den verbleibenden Sider-Prozess zuverlässig, sodass Lutris das Spiel sauber beendet.
