# Nebenkostenrechner (Nightly)

Dieses Add-on enthält den jeweils neuesten Stand von `main` des [nebenkostenrechner](https://github.com/larknafets/nebenkostenrechner). Die Version heißt `nightly.JJJJMMTT-<Commit>`. Ein Workflow baut sie jede Nacht, wenn es in den letzten 24 Stunden einen Commit gab, und aktualisiert dann diese Add-on-Konfiguration. Die letzten 7 Images bleiben erhalten.

Bedienung und Login sind wie beim Add-on "Nebenkosten", siehe dessen [Dokumentation](../nebenkostenrechner/DOCS.md).

## Unterschiede zum Release

- **Mieter-Login je Wohnung:** Statt `mieter_password` gibt es `mieter_wohnung1_password` und `mieter_wohnung2_password`. Nach dem Update neu setzen, sonst können sich Mieter:innen nicht anmelden.
- **Eigene Daten:** Die Datenbank liegt im eigenen Add-on-Ordner unter `/addon_configs/<repo>_nebenkostenrechner-nightly`. Der Release-Add-on bleibt unberührt, ein Wechsel nimmt aber auch keine Daten mit.
- **Nie zurückkopieren:** Der Nightly kann die Datenbank auf ein neueres Schema bringen. Die Datenbank des Nightly nicht in den Release-Add-on kopieren.
