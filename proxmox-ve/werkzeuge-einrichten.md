# Labor und Werkzeuge einrichten

*Erstellt am 18.12.2026. Das Hyper-V-Labor mit verschachtelter Virtualisierung wurde nicht aufgebaut; die Skripte liefen im Cloud-Container ohne KVM.*

## Rechner (Lehrplan)

| Name | Rolle |
|---|---|
| `pve1` bis `pve3` | Proxmox-VE-Knoten (verschachtelt unter Hyper-V), privater Switch `Lab-PVE` |
| `pbs1` (optional) | Proxmox Backup Server |

## Werkzeuge für die Skripte (Linux)

```bash
sudo apt update
sudo apt install python3 iproute2 lvm2 qemu-utils
python3 --version; qemu-img --version | head -n 1
```

*Erwartet im Test:* eine Python-3-Version und `qemu-img version 8.2.2` (neuere Versionen sind möglich). Die Module 04, 05 und 06 brauchen root-Rechte und ein System mit Namensräumen; Modul 05 zusätzlich mit Device-Mapper, wenn `lvcreate` gelingen soll (im Cloud-Container nicht der Fall).

## Aufräumen

Die Skripte entfernen ihre Namensräume, Bridges, Loop-Geräte und temporären Ordner selbst. Prüfe nach einem Abbruch mit `ip netns list`, `ip link show p06-br`, `losetup -a` und entferne Reste von Hand.
