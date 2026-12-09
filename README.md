# StorageBox Sync

Připojí Hetzner Storage Box (nebo jiný SFTP server) jako disk ve Windows nebo složku na Macu. Soubory se ukládají nejdřív do počítače a na server se nahrávají na pozadí. Stav nahrávání ukazuje ikona u hodin (Windows) nebo v horní liště (Mac).

## Stažení

| Systém | Verze | Soubor |
|---|---|---|
| Windows 10/11 (64bit) | 1.3.1 | [StorageBoxSync-Setup-1.3.1-x64.exe](https://github.com/danielkarchnak/storagebox-sync/releases/download/windows-v1.3.1/StorageBoxSync-Setup-1.3.1-x64.exe) |
| macOS 14 a novější (Apple Silicon i Intel) | 1.2.0 | [StorageBoxSync-1.2.0.dmg](https://github.com/danielkarchnak/storagebox-sync/releases/download/mac-v1.2.0/StorageBoxSync-1.2.0.dmg) |

Starší verze a seznam změn jsou v [Releases](https://github.com/danielkarchnak/storagebox-sync/releases).

## Instalace

Aplikace nejsou podepsané certifikátem, proto systém před prvním spuštěním varuje.

### Windows

1. Spusťte stažený instalátor.
2. Když se objeví „Systém Windows ochránil váš počítač“, klikněte na **Další informace** a pak na **Přesto spustit**.
3. Instalátor podle potřeby doinstaluje WinFsp (ovladač pro připojení disku).

### macOS

1. Otevřete stažený `.dmg` a přetáhněte **StorageBox Sync** do složky Aplikace.
2. Spusťte aplikaci. macOS ji napoprvé zablokuje.
3. Otevřete **Nastavení systému → Soukromí a zabezpečení**, sjeďte dolů a u StorageBox Sync klikněte na **Přesto otevřít**.
4. Když se Klíčenka zeptá na přístup k heslu, zvolte **Vždy povolit**.

Před instalací nové verze ukončete běžící aplikaci.

## Aktualizace

Od verze 1.3.0 (Windows) a 1.2.0 (Mac) aplikace jednou denně zjistí, jestli vyšla nová verze, a ukáže to lištou v hlavním okně. Po kliknutí na **Aktualizovat** novou verzi stáhne, nainstaluje a znovu se spustí. Starší verze je potřeba aktualizovat ručně stažením z tabulky výše.

---

## English

StorageBox Sync mounts a Hetzner Storage Box (or any SFTP server) as a drive on Windows or a folder on macOS. Files are written locally first and uploaded in the background.

Downloads are in the table above and in [Releases](https://github.com/danielkarchnak/storagebox-sync/releases). The apps are not code-signed:

- **Windows:** on the SmartScreen warning click **More info → Run anyway**.
- **macOS:** after the first blocked launch open **System Settings → Privacy & Security** and click **Open Anyway**.

From Windows 1.3.0 and Mac 1.2.0 on, the app checks for a new version once a day, shows it in a bar in the main window and installs it when you click **Update**.
