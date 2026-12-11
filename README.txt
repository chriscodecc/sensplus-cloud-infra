# SensPulse Cloud-Infrastruktur (Azure / Terraform)

Dieses Repository enthält die Infrastructure-as-Code-Konfiguration (Terraform) sowie eine minimale Node.js-Testapplikation für das Cloud-MVP der B2B-Telemetrieplattform **SensPulse**.

Ziel der Architektur ist ein wartungsarmer, kosteneffizienter (< 50 €/Monat) und netzwerkseitig isolierter PaaS-Betrieb auf Microsoft Azure.

---

## 1. Architekturübersicht

Die gesamte Umgebung wird in der Ressourcengruppe `rg-senspuls-dev` (Standardregion `westeurope`) bereitgestellt. Der Web-Traffic wird ausschließlich verschlüsselt über den Azure App Service entgegengenommen; die PostgreSQL-Datenbank ist ohne öffentliche IP-Adresse über Subnetz-Delegation und eine Private DNS Zone im virtuellen Netzwerk gekapselt. Zugangsdaten werden zur Laufzeit über einen Azure Key Vault und eine System-Assigned Managed Identity ohne Klartextspeicherung bezogen.

| Komponente | Ressourcenname | Azure-Dienst / Typ | Konfiguration / SKU |
| :--- | :--- | :--- | :--- |
| **Netzwerk** | `vnet-senspulse-dev` | Virtual Network | Adressraum `10.0.0.0/16` |
| **Frontend-Subnetz** | `snet-app` | Subnet | `10.0.1.0/24` (Delegation: `Microsoft.Web/serverFarms`) |
| **Datenbank-Subnetz** | `snet-db` | Subnet | `10.0.2.0/24` (Delegation: `Microsoft.DBforPostgreSQL/flexibleServers`) |
| **Interne DNS-Auflösung** | `senspulse.postgres.database.azure.com` | Private DNS Zone | Verknüpft mit `vnet-senspulse-dev` |
| **Hosting-Plan** | `asp-senspulse-dev` | App Service Plan | Linux, Burstable `B1` |
| **Web-Applikation** | `app-senspulse-chriscodecc` | Linux Web App | Node.js `20-lts`, `https_only = true`, VNet-Integration, Managed Identity |
| **Secrets Management** | `kv-senspulse-chriscodecc` | Azure Key Vault | Standard SKU, Access Policies (`Get`/`List` für Web-App), Secret `db-password` |
| **Datenbank** | `psql-senspulse-dev-01` | PostgreSQL Flexible Server | Version 16, Burstable `B_Standard_B1ms`, `public_network_access_enabled = false` |

---

## 2. Voraussetzungen

Für die reproduzierbare Ausführung werden folgende Werkzeuge und Zugänge benötigt:

- **Azure-Abonnement** (z. B. *Azure for Students* oder reguläre Subscription) mit Berechtigung zum Anlegen von Ressourcengruppen, Netzwerken, App Services, Key Vaults und PostgreSQL-Instanzen
- **Azure CLI** (`az` >= 2.60)
- **Terraform CLI** (>= 1.6, kompatibel mit `azurerm` Provider ~3.x)
- **PowerShell** (Windows) oder kompatible Shell
- Optional: **Node.js** (>= 20 LTS) für lokale Vorabtests der `server.js`

---

## 3. Projektstruktur

```text
senspulse-cloud-infra/
├── main.tf                 # Provider-Konfiguration und Deklaration aller Azure-Ressourcen
├── variables.tf            # Variablendefinitionen (Region, Zugangsdaten, Parameter)
├── outputs.tf              # Ausgabe der generierten Web-App-URL nach dem Rollout
├── terraform.tfvars        # Lokale Variablenwerte (nicht im Git-Repository enthalten)
├── server.js               # Minimale Node.js-Testapplikation für den HTTPS-Funktionsnachweis
├── .gitignore              # Ausschluss von *.tfstate, .terraform/ und terraform.tfvars
└── README.md               # Projektdokumentation und Bereitstellungsanleitung