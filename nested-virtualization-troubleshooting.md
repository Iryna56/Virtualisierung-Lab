# Nested Virtualization – Hyper-V Troubleshooting

**Datum:** 17.12.2026  
**Lernziel:** Hyper-V innerhalb einer Windows-Server-VM installieren und Fehler systematisch diagnostizieren.

## 1. Ausgangssituation

- Physischer Host: Dell, Intel Core i5-1145G7, Hyper-V.
- Gast: Host1 (Host1.contoso.com), Windows Server, 10 GB RAM.
- VM-Konfigurationsversion: 12.0.
- Installation über Server Manager → Manage → Add Roles and Features → Server Roles → Hyper-V.

Fehlermeldung: `Hyper-V cannot be installed because virtualization support is not enabled in the BIOS.`

## 2. Nested Virtualization aktivieren

Auf dem **physischen Host** PowerShell als Administrator öffnen. VM zunächst regulär herunterfahren. Mit `Get-VM` den Namen und Zustand prüfen (Host1: Off).

```powershell
Get-VM
Set-VMProcessor -VMName "Host1" -ExposeVirtualizationExtensions $true
Get-VMProcessor -VMName "Host1" | Select-Object ExposeVirtualizationExtensions
```

Ergebnis: `True`. Anschließend:

```powershell
Start-VM -Name "Host1"
```

Erneuter Installationsversuch: Fehlermeldung blieb bestehen.

## 3. Diagnose im Gastbetriebssystem

PowerShell als Administrator **innerhalb von Host1** öffnen:

```powershell
Get-CimInstance Win32_Processor | Format-List Name,VirtualizationFirmwareEnabled,VMMonitorModeExtensions,SecondLevelAddressTranslationExtensions
Get-CimInstance Win32_ComputerSystem | Select-Object HypervisorPresent
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard | Select-Object VirtualizationBasedSecurityStatus
Get-CimInstance -Namespace root\Microsoft\Windows\DeviceGuard -ClassName Win32_DeviceGuard | Format-List SecurityServicesConfigured,SecurityServicesRunning
```

| Eigenschaft | Beobachteter Wert | Bedeutung |
|---|---|---|
| VirtualizationFirmwareEnabled | False | Firmware-Virtualisierung wird nicht als verfügbar gemeldet |
| VMMonitorModeExtensions | True | Virtualisierungserweiterungen sichtbar |
| SecondLevelAddressTranslationExtensions | True | SLAT verfügbar |
| HypervisorPresent | True | Ein Hypervisor wird erkannt; allein kein Nachweis einer installierten Hyper-V-Rolle im Gast |
| VirtualizationBasedSecurityStatus | 2 | VBS läuft |
| SecurityServicesConfigured | {0} | Keine Dienste als konfiguriert gemeldet |
| SecurityServicesRunning | {1} | Credential Guard läuft |

Die Ursache wurde durch diese Werte allein nicht eindeutig bewiesen. VBS und Credential Guard wurden nicht deaktiviert.

## 4. Erfolgreiche Fehlerbehebung

Innerhalb von **Host1**, PowerShell als Administrator:

```powershell
bcdedit /set hypervisorlaunchtype auto
Restart-Computer
```

`bcdedit` bearbeitet die Boot Configuration Data (BCD). `hypervisorlaunchtype auto` erlaubt den automatischen Start des Hypervisors beim Systemstart.

Nach dem Neustart wurde die Hyper-V-Installation erneut versucht. Ergebnis laut praktischer Rückmeldung: Die zuvor blockierte Funktion funktioniert. Ein separater Nachweis der vollständig installierten Rolle oder einer gestarteten Level-2-VM liegt noch nicht vor.

## 5. Weitere Überprüfung

Optional nach Abschluss der Installation im Gast:

```powershell
Get-WindowsFeature Hyper-V
Get-VM
```

Die Rolle sollte als installiert angezeigt werden. Ein erfolgreicher Start einer weiteren VM würde die verschachtelte Virtualisierung praktisch bestätigen.

## 6. Architektur

```text
Physischer Host (Level 0)
└── Hyper-V
    └── Host1 / Windows Server (Level 1)
        └── Nested Hyper-V
            ├── VM 1 (Level 2, geplant)
            └── VM 2 (Level 2, geplant)
```

## 7. Merksätze für die IHK

- Nested Virtualization (verschachtelte Virtualisierung) ermöglicht den Betrieb eines Hypervisors innerhalb einer virtuellen Maschine.
- Ein Hypervisor verwaltet virtuelle Maschinen und stellt ihnen virtualisierte Hardware zur Verfügung.
- Intel VT-x stellt CPU-Virtualisierung bereit; SLAT (Second Level Address Translation) unterstützt die hardwaregestützte Speicheradressübersetzung.
- VBS bedeutet Virtualization-Based Security. Credential Guard schützt Anmeldeinformationen mithilfe isolierter Sicherheitsbereiche.
- Troubleshooting: Fehler erfassen → Hypothese bilden → gezielt prüfen → Änderung durchführen → Ergebnis kontrollieren → dokumentieren.
- Sicherheitsfunktionen nicht ohne nachgewiesene Notwendigkeit deaktivieren.

## 8. Weiterführende Dokumentation

- [Microsoft Learn: Run Hyper-V in a virtual machine with nested virtualization](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/nested-virtualization)
- [Microsoft Tech Community: Enable Nested Virtualization on Windows Server 2025](https://techcommunity.microsoft.com/blog/itopstalkblog/enable-nested-virtualization-on-windows-server-2025/4453985)

Hinweis: Die Screenshots werden nicht veröffentlicht, da das Repository öffentlich ist und sie lokale Benutzernamen bzw. Gerätekennungen enthalten können.
