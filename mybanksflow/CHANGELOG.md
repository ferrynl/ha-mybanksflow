## Unreleased security upgrade

- Evaluate Supabase Storage v1.109.2 and rebuild Auth v2.199.0 with patched go-jose and x/net.
- Block stable publication pending actual startup, storage, authentication and upgrade validation.

# 1.0.2

- Vooraf gebouwde en geteste AMD64-container, zonder lokale Docker-build.

# 1.0.1

- Herstelt de installatiefout bij verouderde npm-pakketgegevens.
- Stemt de pakketvergrendeling in de lokale installatie af vóór de schone installatie.
- Bestaande gegevens, sleutels en Cloud-/VPS-installaties blijven ongewijzigd.

# 1.0.0

- Eerste zelfstandige Home Assistant-uitgave.
- Automatische lokale database, opslag, sleutels en beheerdersaccount.
- Eigen login, Home Assistant-ingress en behoud van gegevens bij updates.
- Versiecontrole van databasewijzigingen en koude Home Assistant-back-ups.