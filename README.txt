# SensPulse Cloud-Infrastruktur (Azure / Terraform)

Dieses Repository enthält die Infrastructure-as-Code-Konfiguration (Terraform) sowie eine minimale Node.js-Testapplikation für das Cloud-MVP der B2B-Telemetrieplattform **SensPulse**.

Ziel der Architektur ist ein wartungsarmer, kosteneffizienter (< 50 €/Monat) und netzwerkseitig isolierter PaaS-Betrieb auf Microsoft Azure.

---

## 1. Architekturübersicht

Die gesamte Umgebung wird in der Ressourcengruppe `rg-senspulse-dev` (Standardregion `westeurope`) bereitgestellt. Der Web-Traffic wird ausschließlich verschlüsselt über den Azure App Service entgegengenommen; die PostgreSQL-Datenbank ist ohne öffentliche IP-Adresse über Subnetz-Delegation und eine Private DNS Zone im virtuellen Netzwerk gekapselt.

| Komponente | Ressourcenname | Azure-Dienst / Typ | Konfiguration / SKU |
| :--- | :--- | :--- | :--- |
| **Netzwerk** | `vnet-senspulse-dev` | Virtual Network | Adressraum `10.0.0.0/16` |
| **Frontend-Subnetz** | `snet-app` | Subnet | `10.0.1.0/24` (Delegation: `Microsoft.Web/serverFarms`) |
| **Datenbank-Subnetz** | `snet-db` | Subnet | `10.0.2.0/24` (Delegation: `Microsoft.DBforPostgreSQL/flexibleServers`) |
| **Interne DNS-Auflösung** | `senspulse.postgres.database.azure.com` | Private DNS Zone | Verknüpft mit `vnet-senspulse-dev` |
| **Hosting-Plan** | `asp-senspulse-dev` | App Service Plan | Linux, Burstable `B1` |
| **Web-Applikation** | `app-senspulse-dev-chriscodecc` | Linux Web App | Node.js `20-lts`, `https_only = true`, VNet-Integration |
| **Datenbank** | `psql-senspulse-dev-01` | PostgreSQL Flexible Server | Burstable `B_Standard_B1ms`, `public_network_access_enabled = false` |

---

## 2. Voraussetzungen

Für die reproduzierbare Ausführung werden folgende Werkzeuge und Zugänge benötigt:

* **Azure-Abonnement** (z. B. *Azure for Students* oder reguläre Subscription) mit Berechtigung zum Anlegen von Ressourcengruppen, Netzwerken, App Services und PostgreSQL-Instanzen
* **Azure CLI** (`az` >= 2.60)
* **Terraform CLI** (>= 1.6, kompatibel mit `azurerm` Provider ~3.x)
* **PowerShell** (Windows) oder kompatible Shell
* Optional: **Node.js** (>= 20 LTS) für lokale Vorabtests der `server.js`

---

## 3. Projektstruktur

```text
sensplus-cloud-infra/
├── main.tf                 # Provider-Konfiguration und Deklaration aller Azure-Ressourcen
├── variables.tf            # Variablendefinitionen (Region, Zugangsdaten, Parameter)
├── outputs.tf              # Ausgabe der generierten Web-App-URL nach dem Rollout
├── terraform.tfvars        # Lokale Variablenwerte (nicht im Git-Repository enthalten)
├── server.js               # Minimale Node.js-Testapplikation für den HTTPS-Funktionsnachweis
├── .gitignore              # Ausschluss von *.tfstate, .terraform/ und terraform.tfvars
└── README.md               # Projektdokumentation und Bereitstellungsanleitung
```

---

## 4. Schritt-für-Schritt-Bereitstellung (Infrastruktur)

### Schritt 1: Am Azure-Tenant anmelden

Bereinige zunächst eventuelle zwischengespeicherte Sitzungen und melde dich gezielt am Ziel-Tenant an (umgeht gesperrte Device-Code-Flows bei aktivem Conditional Access):

```powershell
az account clear
az login --tenant <TENANT-ID>
az account set --subscription "<SUBSCRIPTION-ID>"
```

### Schritt 2: Lokale Variablen hinterlegen

Sensible Zugangsdaten sind nicht im Code hinterlegt und über `.gitignore` geschützt. Lege im Projektverzeichnis eine Datei `terraform.tfvars` an und befülle die in `variables.tf` definierten Variablen:

```hcl
location          = "westeurope"
db_admin_username = "<DB-ADMIN-USER>"
db_admin_password = "<SICHERES-PASSWORT>"
```

*(Hinweis: Bei Nutzung einer regulären Produktiv-Subscription ohne Regionsbeschränkung kann `location` hier auf `"germanywestcentral"` umgestellt werden, ohne die `main.tf` anzupassen.)*

### Schritt 3: Terraform initialisieren und prüfen

```powershell
terraform init
terraform validate
```

* `terraform init` lädt das in `.terraform.lock.hcl` fixierte `azurerm`-Provider-Plugin herunter.
* `terraform validate` bestätigt die Syntax- und Referenzfreiheit (`Success! The configuration is valid.`).

### Schritt 4: Ausführungsplan erstellen und anwenden

```powershell
terraform plan -out=tfplan
terraform apply "tfplan"
```

Der Rollout legt alle **9 Ressourcen** in der korrekten Abhängigkeitsreihenfolge an und dauert (bedingt durch die Subnetz-Delegation des PostgreSQL Flexible Servers) rund **5 bis 7 Minuten**. Nach Abschluss gibt Terraform die öffentliche URL der Web-App aus (`webapp_url = "https://app-senspulse-dev-chriscodecc.azurewebsites.net"`).

*(Hinweis zur Idempotenz: Ein `lifecycle`-Block in der Datenbank-Ressource ignoriert nachträgliche Änderungen an `zone` und `high_availability.0.standby_availability_zone`, sodass ein erneutes `terraform plan` sauber `No changes.` meldet.)*

---

## 5. Deployment der Node.js-Testapplikation (`server.js`)

Infrastruktur (Terraform) und Anwendungscode sind bewusst getrennt. Um die Lauffähigkeit des App Service nachzuweisen, wird die im Projekt enthaltene `server.js` als ZIP-Paket auf die bestehende Web-App ausgerollt:

```powershell
Compress-Archive -Path .\server.js -DestinationPath .\app.zip -Force
az webapp deploy --resource-group rg-senspulse-dev --name app-senspulse-dev-chriscodecc --src-path .\app.zip --type zip
Remove-Item .\app.zip
```

---

## 6. Verifikation der Sicherheits- und Funktionsanforderungen

Nach erfolgreichem Rollout lassen sich die technischen Anforderungen aus der Spezifikation direkt per Azure CLI und Browser prüfen:

1. **HTTPS-Zwang am Frontend prüfen** (erwartet `"httpsOnly": true`):
   ```powershell
   az webapp show --resource-group rg-senspulse-dev --name app-senspulse-dev-chriscodecc --query '{"name":name, "httpsOnly":httpsOnly}'
   ```

2. **Netzwerkisolation der Datenbank prüfen** (erwartet `"publicNetworkAccess": "Disabled"`):
   ```powershell
   az postgres flexible-server show --resource-group rg-senspulse-dev --name psql-senspulse-dev-01 --query '{"name":name, "publicNetworkAccess":network.publicNetworkAccess}'
   ```

3. **Erreichbarkeit im Browser prüfen:**
   Rufe `https://app-senspulse-dev-chriscodecc.azurewebsites.net` auf (der initiale Container-Kaltstart dauert ca. 15–30 Sekunden). Die Anwendung antwortet über HTTPS mit `Läuft auf Azure!`.

---

## 7. Rückbau der Ressourcen (Cleanup)

Um nach Abschluss der Tests unnötige laufende Kosten zu vermeiden, lässt sich die gesamte Umgebung vollständig zurückbauen:

```powershell
terraform destroy
```