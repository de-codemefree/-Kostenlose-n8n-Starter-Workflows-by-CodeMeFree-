# ⚡ Kostenlose n8n Starter-Workflows (by CodeMeFree)

Sammlung kostenloser, sauber dokumentierter **n8n Workflow-Templates** für kleine Betriebe, Selbstständige und Teams ohne eigene IT-Abteilung.

Alle Templates sind:
- ✅ **Sofort importierbar** (`Import from File` in jeder n8n Cloud- oder Self-Hosted-Instanz)
- 🔒 **Sicher aufgebaut** (`active: false`, keinerlei echte API-Keys – nur klar markierte `PLACEHOLDER_*`)
- 📝 **Auf Deutsch dokumentiert** (inkl. farbiger Canvas Sticky Notes direkt im Workflow)

---

## 📦 Enthaltene kostenlose Workflows

| Workflow-Datei | Nutzen | Einrichtungszeit |
| :--- | :--- | :---: |
| [`website-uptime-ssl-monitor-v2.json`](./free-workflows/website-uptime-ssl-monitor-v2.json) | **Neu (v2):** Prüft alle 15 Min. Website-Uptime & optionalen Seiteninhalt (fängt HTTP-200-Fehlerseiten ab), alarmiert erst nach 2 Fehlern (1× DOWN, 1× RECOVERY ohne Spam) und überwacht echte SSL-Restlaufzeiten (30/14/7 Tage, 1×/24h via CertSpotter, 0 API-Keys). 👉 [Ausführliche Anleitung & Direkt-Download](https://codemefree.de/kostenlos-website-uptime-ssl-monitor-n8n/) | ~2 Min. |
| [`kontaktformular-zu-email-und-slack-alert.json`](./free-workflows/kontaktformular-zu-email-und-slack-alert.json) | Nimmt Website-Kontaktformulare per Webhook entgegen, bereinigt die Felder (E-Mail kleinschreiben, Leerzeichen entfernen) und sendet sofort eine übersichtliche Team-Benachrichtigung. | ~5 Min. |
| [`website-uptime-monitor-mit-alarm.json`](./free-workflows/website-uptime-monitor-mit-alarm.json) | Schmale v1-Basisversion: Prüft alle 15 Minuten auf HTTP 200 OK und schlägt bei Ausfall Alarm. | ~5 Min. |

---

## 🚀 So importierst du einen Workflow in n8n

1. Öffne deine n8n-Instanz und erstelle einen neuen Workflow.
2. Klicke oben rechts auf das Menü (**⋯**) → **Import from File**.
3. Wähle eine `.json`-Datei aus dem Ordner `free-workflows/` aus.
4. Ersetze die auf den Sticky Notes markierten `PLACEHOLDER_*`-Werte durch deine eigenen Daten.
5. Teste einen Durchlauf und schalte den Workflow oben rechts auf **Active**.

---

## 🔗 Mehr produktionsreife Templates & individuelle Automatisierung

Du suchst fertige Schnittstellen-Templates für **Shopify, HubSpot, Klaviyo, Salesforce, Stripe, Pipedrive, Airtable, Notion oder Slack** – oder möchtest wiederkehrende Abläufe in deinem Betrieb individuell automatisieren lassen?

👉 **Fertige n8n Workflow-Templates:** [codemefree.de/workflows](https://codemefree.de/workflows/)  
👉 **Individuelle Automatisierung & KI-Lösungen für kleine Betriebe:** [codemefree.de](https://codemefree.de/)  
👉 **Unverbindliche Anfrage:** [codemefree.de/kontakt](https://codemefree.de/kontakt/)

---

*Hinweis: Alle genannten Produkt- und Markennamen sind Eigentum ihrer jeweiligen Inhaber. CodeMeFree ist ein unabhängiger Anbieter.*
