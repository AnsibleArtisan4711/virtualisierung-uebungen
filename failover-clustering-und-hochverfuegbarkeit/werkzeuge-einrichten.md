# Werkzeuge einrichten (P60)

*Erstellt am 18.12.2026. Die Skripte wurden im Container als Python-Modelle ausgeführt, nicht auf Windows.*

## Was du brauchst

| Was | Wofür |
|---|---|
| Ubuntu 24.04 (VM oder WSL) mit `bash` und `python3` | alle Skripte |
| optional: **Windows-Testlabor** (zwei Hyper-V-Hosts `hv01`/`hv02`, Domänencontroller `dc01`, Speicher `san01`, privater Switch `Lab-Cluster`) mit Evaluierungs-Software des Herstellers | Schritte „Auf einem echten System“, im Kurs nicht ausgeführt |

## Regeln

Clusterbefehle nur im abgeschotteten Testlabor ausführen; `New-Cluster` und Ausfalltests ändern oder stören Server.

## Aufräumen

Die Skripte legen keine Dateien außerhalb des Modulordners an.
