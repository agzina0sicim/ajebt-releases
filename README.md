# Jellyfin Desktop (Windows x64) – Releases

Dieses Repository stellt ausschließlich die fertigen Windows-x64-Binaries, Prüfsummen (`SHA256SUMS.txt`) und Update-Pakete für den integrierten Updater bereit.

Der Quellcode wird in einem privaten Repository gepflegt.

## Erst-Installation

1. ZIP mit `jellyfin-desktop.exe` und `libmpv-2.dll` (64-Bit) in einen benutzerbeschreibbaren Ordner entpacken (z. B. `%LOCALAPPDATA%\Programs\Jellyfin Desktop` — **nicht** `C:\Program Files`, damit der In-App-Updater die EXE ersetzen kann).
2. `jellyfin-desktop.exe` starten.

## Updates

Der integrierte Updater prüft beim Start automatisch die neueste Version in diesem Repository und lädt nach einem Klick auf **„Herunterladen & neu starten“** die neue `jellyfin-desktop.exe` herunter, prüft die SHA-256-Prüfsumme und ersetzt die Anwendung sicher.