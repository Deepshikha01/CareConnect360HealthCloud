# CareConnect 360 Health Cloud

A polished Salesforce Health Cloud project built with Salesforce DX, Apex, Lightning components, and OmniStudio to support care-centric business processes and digital experiences.

## Why this project stands out

This repository showcases a modern, source-driven Salesforce implementation focused on healthcare workflows and patient engagement. It combines core platform development with OmniStudio-based automation to demonstrate practical enterprise-ready solutions.

### Highlights

- 💙 Health Cloud-oriented metadata structure
- 🧠 OmniStudio components for data transformation and process orchestration
- ⚡ Lightning UI assets with Aura and LWC
- 🔄 Source-driven development using Salesforce DX
- 🛠️ Apex, triggers, layouts, and permissions built for scalable customization

## Project structure

```text
CareConnect360HealthCloud/
├── config/                      # Scratch org and project configuration
├── force-app/main/default/      # Main metadata package
│   ├── applications/            # App definitions
│   ├── aura/                    # Aura bundles
│   ├── classes/                 # Apex classes
│   ├── components/              # Lightning components
│   ├── flexipages/              # Lightning pages
│   ├── layouts/                 # Page layouts
│   ├── lwc/                     # Lightning Web Components
│   ├── objects/                 # Custom objects and fields
│   ├── omniDataTransforms/      # OmniStudio DataMappers
│   ├── omniIntegrationProcedures/ # OmniStudio integration procedures
│   ├── omniUiCard/              # OmniStudio FlexCards
│   ├── permissionsets/          # Permission sets
│   ├── staticresources/         # Static assets
│   ├── tabs/                    # Custom tabs
│   └── triggers/                # Apex triggers
├── manifest/                    # Package.xml-based metadata manifest
├── scripts/                     # Automation and helper scripts
├── sfdx-project.json            # Salesforce DX project config
└── README.md                    # Project overview
```

## Tech stack

- Salesforce DX
- Apex
- Aura
- Lightning Web Components (LWC)
- OmniStudio
- Metadata API / Source Tracking
- VS Code + Salesforce Extensions

## Getting started

1. Install the Salesforce CLI and the Salesforce Extension Pack for VS Code.
2. Authenticate an org:
   ```bash
   sf org login web --alias careconnect360
   ```
3. Retrieve or deploy metadata as needed:
   ```bash
   sf project retrieve start --metadata OmniDataTransform --target-org careconnect360
   sf project deploy start --target-org careconnect360
   ```
4. Open the org in the browser:
   ```bash
   sf org open --target-org careconnect360
   ```

## What this project demonstrates

This project reflects strong Salesforce development capabilities in areas such as:

- declarative and programmatic customization
- source-driven architecture
- OmniStudio-based automation and data handling
- reusable Lightning UI development
- clean metadata organization for collaboration and deployment

## Next step

This repository is well-suited for showcasing Salesforce development skills in interviews, portfolio reviews, and technical discussions focused on Health Cloud, OmniStudio, and modern DX practices.

