# Multi-Tier Supply Chain ESG & EU Digital Product Passport (DPP) Knowledge Graph

[![OWL 2 RL](https://img.shields.io/badge/Ontology-OWL%202%20RL-1f6feb?style=for-the-badge)](https://www.w3.org/TR/owl2-profiles/#OWL_2_RL)
[![SWRL & Drools](https://img.shields.io/badge/Rules-SWRL%20%2F%20Drools-8957e5?style=for-the-badge)](https://www.w3.org/Submission/SWRL/)
[![W3C SHACL](https://img.shields.io/badge/Validation-W3C%20SHACL-da3633?style=for-the-badge)](https://www.w3.org/TR/shacl/)
[![RDF-star](https://img.shields.io/badge/Provenance-RDF--star%20%2F%20SPARQL--star-2ea043?style=for-the-badge)](https://w3c.github.io/rdf-star/cg-spec/)
[![GS1 EPCIS 2.0](https://img.shields.io/badge/Standard-GS1%20GTIN%20%2F%20GLN%20%2F%20EPCIS-f78166?style=for-the-badge)](https://www.gs1.org/standards/epcis)
[![EU ESPR DPP](https://img.shields.io/badge/Compliance-EU%20ESPR%20DPP%20%26%20GHG%20Scope%201--3-0969da?style=for-the-badge)](https://commission.europa.eu/energy-climate-change-environment/standards-tools-and-labels/products-labelling-rules-and-requirements/sustainable-products/ecodesign-sustainable-products-regulation_en)
[![Ontotext GraphDB](https://img.shields.io/badge/Triplestore-Ontotext%20GraphDB%2011.5-0a3069?style=for-the-badge)](https://www.ontotext.com/products/graphdb/)

An industry-grade **Semantic Web & Enterprise Knowledge Graph** engineered for end-to-end **Tier 1–3 supply chain traceability**, **GHG Protocol Scope 1–3 carbon accounting**, **WMS/ERP operational bottleneck detection**, and automated **EU Ecodesign for Sustainable Products Regulation (ESPR) Digital Product Passport (DPP)** compliance governance.

Developed in **Protégé 5.6** (OWL 2 RL / Pellet / SWRL Drools) and deployed on **Ontotext GraphDB 11.5** (`OWL2-RL` reasoner, `RDF-star`, `SPARQL-star`, and transactional `W3C SHACL` validation).

---

## Table of Contents

1. [Executive Summary & Business Problem](#1-executive-summary--business-problem)
2. [System Architecture](#2-system-architecture)
3. [Visual Proof: Multi-Tier Provenance & Inference in GraphDB](#3-visual-proof-multi-tier-provenance--inference-in-graphdb)
4. [Ontological Engineering & Formal Design Patterns](#4-ontological-engineering--formal-design-patterns)
5. [Vocabulary Reference (TBox, RBox & Data Properties)](#5-vocabulary-reference-tbox-rbox--data-properties)
6. [Deductive Reasoning Engine (SWRL + Pellet / Drools)](#6-deductive-reasoning-engine-swrl--pellet--drools)
7. [Edge-Level Provenance & Carbon Analytics (RDF-star & SPARQL-star)](#7-edge-level-provenance--carbon-analytics-rdf-star--sparql-star)
8. [Transactional Data Governance (W3C SHACL Gatekeeper)](#8-transactional-data-governance-w3c-shacl-gatekeeper)
9. [Repository Structure & Reproduction Guide](#9-repository-structure--reproduction-guide)

---

## 1. Executive Summary & Business Problem

Modern hardware and industrial supply chains distribute manufacturing across multiple sub-tiers (raw material extraction in Tier 3, component fabrication in Tier 2, and final OEM assembly in Tier 1). In conventional relational ERP/WMS architectures, three critical compliance and operational blind spots emerge:

1. **Multi-Tier ESG Blindness:** When a Tier 3 raw material supplier operates with an expired environmental audit certificate, tabular relational joins struggle to propagate that compliance failure transitively across variable-depth Bills of Materials (BOMs) to block the final product's **EU Digital Product Passport**.
2. **Siloed Operational Signals:** Delayed logistics shipments (planned vs. actual delivery dates) and warehouse inventory drops below safety stock thresholds remain isolated inside separate WMS/ERP logs rather than triggering unified semantic risk classifications.
3. **Lack of Edge-Level Auditability & Temporal History:** Standard triple stores cannot attach emission factors, transport corridors, or extraction confidence scores directly to supplier relationships without complex reification, nor can they distinguish between *real-world valid time* and *database transaction time* during compliance audits.

This Knowledge Graph resolves all four challenges natively through formal **Description Logics ($\mathcal{SROIQ(D)}$ / OWL 2 RL)**, **SWRL deductive rules**, **EAVT bi-temporal state modeling**, **RDF-star edge annotations**, and **W3C SHACL transactional constraints**.

---

## 2. System Architecture

```mermaid
flowchart TB
    subgraph L1["1. Ontological Modeling Layer (Protégé 5.6)"]
        TBOX["TBox: Disjoint Domain Classes<br/>(OntoClean +R Sortals vs ~R Roles)"]
        RBOX["RBox: Transitive BOM & Inverse Properties<br/>(sc:hasUpstreamBatch, owl:inverseOf)"]
        EAVT["EAVT Bi-Temporal Pattern<br/>(Valid Time + Transaction Time)"]
        SWRL["SWRL / Drools Deductive Rules<br/>(Delayed Shipment, WMS Bottleneck, Blocked DPP)"]
    end

    subgraph L2["2. Reasoning & Storage Engine (Ontotext GraphDB 11.5)"]
        OWLRL["OWL2-RL (Optimized) Materialization<br/>Transitive Tier 1 → Tier 2 → Tier 3 Closure"]
        RDFSTAR["RDF-star &lt;&lt; s p o &gt;&gt; Edge Metadata<br/>Emission Factors, Corridors & Confidence Scores"]
    end

    subgraph L3["3. Transactional Governance & Query Layer"]
        SHACL["W3C SHACL Gatekeeper (rdf4j:SHACLShapeGraph)<br/>Blocks Expired ESG Certs & Malformed GS1 GTINs"]
        SPARQL["SPARQL 1.1 & SPARQL-star Audit Endpoints<br/>Scope 1–3 Roll-ups & DPP Readiness Checks"]
    end

    TBOX & RBOX & EAVT & SWRL -->|"supply-chain-dpp.ttl"| OWLRL
    OWLRL <--> RDFSTAR
    SHACL -->|"Pre-Commit Validation"| OWLRL
    OWLRL & RDFSTAR --> SPARQL
```

---

## 3. Visual Proof: Multi-Tier Provenance & Inference in GraphDB

The GraphDB Workbench visualization below demonstrates the materialized knowledge graph rooted at the finished Tier 1 AI compute node (`sc:PROD_AI_NODE_001`):

![Multi-Tier Supply Chain Provenance & OWL 2 RL Inference in GraphDB](./graphdb-multi-tier-provenance.png)

### What This Graph Proves

* **Automatic Multi-Tier Transitive Closure (`sc:hasUpstreamBatch`):** Although `sc:PROD_AI_NODE_001` is only asserted as `sc:directlyAssembledFrom` the Tier 2 HBM3e memory module (`sc:BATCH_HBM3E_T2_001`), the **OWL 2 RL reasoner** automatically infers a direct `sc:hasUpstreamBatch` edge to the Tier 3 lithium raw material lot (`sc:BATCH_LITHIUM_T3_001`).
* **Transitive ESG Compliance Propagation (`sc:BlockedDPPProduct`):** `sc:BATCH_LITHIUM_T3_001` is supplied by `sc:ORG_TIER3_NORDIC_METALS`, which holds `sc:CERT_ESG_TIER3_EXPIRED` (expired `2025-11-30`). The deductive rule engine traverses the inferred multi-tier chain and automatically classifies `sc:PROD_AI_NODE_001` under `sc:BlockedDPPProduct`, halting issuance of `sc:DPP_EU_2026_9901`.
* **Operational & Logistics Risk Materialization:**
  * `sc:EVT_SHIP_HBM3E_01` (Hamburg GLN `4012345000015` $\rightarrow$ Helsinki GLN `6412345000098`) arrived on `2026-12-09` against a planned delivery date of `2026-12-03`, triggering automatic classification as `sc:DelayedShipmentEvent`.
  * `sc:INV_WMS_HBM3E_01` tracks 12 available units against a 50-unit safety threshold at Helsinki, triggering automatic classification as `sc:InventoryBottleneckRecord`.
* **Bi-Temporal Incident Audit Trail:** `sc:PROD_AI_NODE_001` maintains immutable historical states (`sc:STATE_EAVT_01_ORDER` and `sc:STATE_EAVT_02_INCIDENT`) separating real-world event occurrence (`sc:validStartTime`) from ledger ingestion (`sc:transactionTimestamp`).

---

## 4. Ontological Engineering & Formal Design Patterns

* **Namespace URI:** `http://neurozeljko.org/ontologies/supply-chain-esg#` (Prefix: `sc:`)
* **OntoClean Rigidity Separation (`+R` vs. `~R`):** Legal entities (`sc:SupplyChainOrganization`, rigid sortal `+R`) are strictly separated from the contextual roles they play in a given transaction (`sc:SupplyChainRole`, anti-rigid role `~R` — `Tier1OEMSupplierRole`, `Tier2ComponentSupplierRole`, `Tier3RawMaterialSupplierRole`, `LogisticsCarrierRole`). This prevents identity collapse when a single enterprise acts as an OEM in one BOM and a Tier 2 supplier in another.
* **Mutual Disjointness Axioms:** Top-level domain classes (`DigitalProductPassport`, `ESGAuditCertificate`, `LifecyclePhaseState`, `SupplyChainEvent`, `SupplyChainOrganization`, `SupplyChainRole`, `TraceableBatchEntity`, `WarehouseLocation`, `WMSInventoryRecord`) and batch tiers (`RawMaterialBatch`, `SubAssemblyBatch`, `FinishedHardwareProduct`) are declared pairwise disjoint (`owl:AllDisjointClasses`) to guarantee immediate inconsistency detection during reasoning.
* **Entity–Attribute–Value–Time (EAVT) Bi-Temporal Reification:** Lifecycle transitions are modeled as first-class `sc:LifecyclePhaseState` individuals carrying both `sc:validStartTime` (`xsd:dateTime`) and `sc:transactionTimestamp` (`xsd:dateTime`), enabling point-in-time regulatory reconstruction.

---

## 5. Vocabulary Reference (TBox, RBox & Data Properties)

### Core Classes (`TBox`)

| Class IRI | Superclass | Semantic Role & Standard Alignment |
| :--- | :--- | :--- |
| `sc:TraceableBatchEntity` | `owl:Thing` | Abstract traceable lot/unit identified by GS1 GTIN & Batch/Lot |
| `sc:RawMaterialBatch` | `sc:TraceableBatchEntity` | Tier 3 upstream raw material batch (e.g., battery-grade lithium) |
| `sc:SubAssemblyBatch` | `sc:TraceableBatchEntity` | Tier 2 intermediate component module (e.g., HBM3e memory stack) |
| `sc:FinishedHardwareProduct` | `sc:TraceableBatchEntity` | Tier 1 serialized OEM hardware unit subject to EU ESPR DPP |
| `sc:BlockedDPPProduct` | `sc:TraceableBatchEntity` | **Inferred** non-compliant product blocked from EU DPP issuance |
| `sc:DigitalProductPassport` | `owl:Thing` | EU ESPR digital compliance record linked via `sc:governsProduct` |
| `sc:SupplyChainOrganization` | `owl:Thing` | Legal corporate entity (`+R` rigid sortal) |
| `sc:SupplyChainRole` | `owl:Thing` | Contextual tier/carrier role (`~R` anti-rigid role) |
| `sc:ESGAuditCertificate` | `owl:Thing` | Third-party sustainability & due-diligence audit credential |
| `sc:SupplyChainEvent` | `owl:Thing` | GS1 EPCIS 2.0 traceability event superclass |
| `sc:ShipmentObjectEvent` | `sc:SupplyChainEvent` | EPCIS `ObjectEvent` tracking inter-facility freight movement |
| `sc:DelayedShipmentEvent` | `sc:ShipmentObjectEvent` | **Inferred** shipment where `actualDeliveryDate > plannedDeliveryDate` |
| `sc:ManufacturingTransformationEvent` | `sc:SupplyChainEvent` | EPCIS `TransformationEvent` converting input lots into outputs |
| `sc:LifecycleIncidentEvent` | `sc:SupplyChainEvent` | Disruption or audit failure event in the supply network |
| `sc:WarehouseLocation` | `owl:Thing` | Physical plant or logistics hub identified by 13-digit GS1 GLN |
| `sc:WMSInventoryRecord` | `owl:Thing` | Warehouse Management System stock snapshot |
| `sc:InventoryBottleneckRecord` | `sc:WMSInventoryRecord` | **Inferred** stock shortage (`availableStockUnits < safetyStockThreshold`) |
| `sc:LifecyclePhaseState` | `owl:Thing` | EAVT bi-temporal state node recording valid & transaction timestamps |

### Object Properties (`RBox`)

| Property IRI | Domain | Range | OWL Characteristics |
| :--- | :--- | :--- | :--- |
| `sc:hasUpstreamBatch` | `sc:TraceableBatchEntity` | `sc:TraceableBatchEntity` | **`owl:TransitiveProperty`** |
| `sc:directlyAssembledFrom` | `sc:TraceableBatchEntity` | `sc:TraceableBatchEntity` | `rdfs:subPropertyOf sc:hasUpstreamBatch` |
| `sc:hasDigitalProductPassport` | `sc:FinishedHardwareProduct` | `sc:DigitalProductPassport` | `owl:FunctionalProperty` |
| `sc:governsProduct` | `sc:DigitalProductPassport` | `sc:FinishedHardwareProduct` | **`owl:inverseOf sc:hasDigitalProductPassport`** |
| `sc:suppliedByOrganization` | `sc:TraceableBatchEntity` | `sc:SupplyChainOrganization` | Links batch/product to responsible supplier |
| `sc:playsSupplyChainRole` | `sc:SupplyChainOrganization` | `sc:SupplyChainRole` | Binds `+R` organization to `~R` role |
| `sc:holdsESGCertificate` | `sc:SupplyChainOrganization` | `sc:ESGAuditCertificate` | Associates supplier with third-party audit |
| `sc:hasLifecycleState` | `sc:TraceableBatchEntity` | `sc:LifecyclePhaseState` | Attaches EAVT bi-temporal history |
| `sc:involvedBatch` | `sc:ShipmentObjectEvent` | `sc:TraceableBatchEntity` | EPCIS `epcList` / `quantityList` reference |
| `sc:shippedFromLocation` | `sc:ShipmentObjectEvent` | `sc:WarehouseLocation` | EPCIS `sourceList` origin GLN |
| `sc:shippedToLocation` | `sc:ShipmentObjectEvent` | `sc:WarehouseLocation` | EPCIS `destinationList` target GLN |
| `sc:operatedByOrganization` | `sc:SupplyChainEvent` | `sc:SupplyChainOrganization` | Event operator / carrier organization |
| `sc:consumedInputBatch` | `sc:ManufacturingTransformationEvent` | `sc:TraceableBatchEntity` | EPCIS `inputEPCList` component |
| `sc:producedOutputBatch` | `sc:ManufacturingTransformationEvent` | `sc:TraceableBatchEntity` | EPCIS `outputEPCList` finished good |
| `sc:storedAtWarehouse` | `sc:WMSInventoryRecord` | `sc:WarehouseLocation` | Physical warehouse location of stock |
| `sc:tracksBatchInventory` | `sc:WMSInventoryRecord` | `sc:TraceableBatchEntity` | Material batch tracked in WMS |

### Data Properties (19 Attributes)

* **GS1 Identification:** `sc:gs1GTIN` (`xsd:string`), `sc:gs1BatchLotCode` (`xsd:string`), `sc:gs1SerialNumber` (`xsd:string`), `sc:gs1GLN` (`xsd:string`)
* **GHG Protocol Emissions & Valuation:** `sc:scope1DirectKgCO2e` (`xsd:double`), `sc:scope2EnergyKgCO2e` (`xsd:double`), `sc:scope3UpstreamKgCO2e` (`xsd:double`), `sc:unitValueEur` (`xsd:double`)
* **ERP / WMS Logistics & Stock:** `sc:plannedDeliveryDate` (`xsd:date`), `sc:actualDeliveryDate` (`xsd:date`), `sc:availableStockUnits` (`xsd:integer`), `sc:safetyStockThreshold` (`xsd:integer`)
* **EAVT Bi-Temporal Ledger:** `sc:lifecyclePhaseName` (`xsd:string`), `sc:validStartTime` (`xsd:dateTime`), `sc:transactionTimestamp` (`xsd:dateTime`)
* **ESG Audit & EU ESPR DPP:** `sc:auditCertificateId` (`xsd:string`), `sc:auditorOrganizationName` (`xsd:string`), `sc:certificateValidUntil` (`xsd:date`), `sc:dppPassportCode` (`xsd:string`)

---

## 6. Deductive Reasoning Engine (SWRL + Pellet / Drools)

Three deterministic **SWRL** rules operate alongside **OWL 2 RL** property axioms to derive operational and regulatory classifications without manual tagging:

### Rule 1: Late Delivery Detection (`SWRL_01_DelayedShipment`)
```swrl
sc:ShipmentObjectEvent(?e) ^ sc:plannedDeliveryDate(?e, ?plan) ^
sc:actualDeliveryDate(?e, ?actual) ^ temporal:after(?actual, ?plan)
  -> sc:DelayedShipmentEvent(?e)
```
* **Materialized Result:** `sc:EVT_SHIP_HBM3E_01` (`2026-12-09` > `2026-12-03`) $\rightarrow$ `rdf:type sc:DelayedShipmentEvent`.

### Rule 2: WMS Safety Stock Bottleneck Detection (`SWRL_02_InventoryBottleneck`)
```swrl
sc:WMSInventoryRecord(?inv) ^ sc:availableStockUnits(?inv, ?avail) ^
sc:safetyStockThreshold(?inv, ?min) ^ swrlb:greaterThan(?min, ?avail)
  -> sc:InventoryBottleneckRecord(?inv)
```
* **Materialized Result:** `sc:INV_WMS_HBM3E_01` (`12 < 50`) $\rightarrow$ `rdf:type sc:InventoryBottleneckRecord`.

### Rule 3: Transitive Multi-Tier ESG Audit Check & DPP Block (`SWRL_03_BlockedDPP_ExpiredCert`)
```swrl
sc:FinishedHardwareProduct(?prod) ^ sc:hasUpstreamBatch(?prod, ?batch) ^
sc:suppliedByOrganization(?batch, ?org) ^ sc:holdsESGCertificate(?org, ?cert) ^
sc:certificateValidUntil(?cert, ?exp) ^ temporal:before(?exp, "2026-12-11"^^xsd:date)
  -> sc:BlockedDPPProduct(?prod)
```
* **Materialized Result:** `sc:PROD_AI_NODE_001` $\xrightarrow{\text{transitive}}$ `sc:BATCH_LITHIUM_T3_001` $\rightarrow$ `sc:ORG_TIER3_NORDIC_METALS` $\rightarrow$ `sc:CERT_ESG_TIER3_EXPIRED` (`2025-11-30`) $\rightarrow$ `rdf:type sc:BlockedDPPProduct`.

---

## 7. Edge-Level Provenance & Carbon Analytics (RDF-star & SPARQL-star)

To avoid blank-node reification bloat, edge-specific sustainability parameters (emission intensity per kg, multimodal transport corridor, NLP/document extraction confidence, and PROV-O source lineage) are asserted directly on `sc:suppliedByOrganization` triples using **RDF-star (`<< s p o >>`)**:

```sparql
PREFIX sc: [http://neurozeljko.org/ontologies/supply-chain-esg#](http://neurozeljko.org/ontologies/supply-chain-esg#)
PREFIX prov: [http://www.w3.org/ns/prov#](http://www.w3.org/ns/prov#)
PREFIX xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#)

INSERT DATA {
  << sc:BATCH_LITHIUM_T3_001 sc:suppliedByOrganization sc:ORG_TIER3_NORDIC_METALS >>
      sc:emissionFactorKgCO2ePerKg "14.8"^^xsd:double ;
      sc:transportCorridor "Kiruna-Rail-Hamburg" ;
      sc:extractionConfidenceScore "0.94"^^xsd:double ;
      prov:wasDerivedFrom "Graphwise-ESG-Audit-Corpus-2026" .

  << sc:BATCH_HBM3E_T2_001 sc:suppliedByOrganization sc:ORG_TIER2_BAVARIA_MICRO >>
      sc:emissionFactorKgCO2ePerKg "28.4"^^xsd:double ;
      sc:transportCorridor "Munich-AirFreight-Helsinki" ;
      sc:extractionConfidenceScore "0.99"^^xsd:double ;
      prov:wasDerivedFrom "Kinaxis-ERP-Customs-Manifest-882" .

  << sc:PROD_AI_NODE_001 sc:suppliedByOrganization sc:ORG_TIER1_HELSINKI_AI >>
      sc:emissionFactorKgCO2ePerKg "41.2"^^xsd:double ;
      sc:transportCorridor "Helsinki-OEM-Final-Assembly" ;
      sc:extractionConfidenceScore "1.0"^^xsd:double ;
      prov:wasDerivedFrom "EU-ESPR-DPP-Registry-2026" .
}
```

### Analytical SPARQL-star Audit Query
```sparql
PREFIX sc: [http://neurozeljko.org/ontologies/supply-chain-esg#](http://neurozeljko.org/ontologies/supply-chain-esg#)
PREFIX prov: [http://www.w3.org/ns/prov#](http://www.w3.org/ns/prov#)

SELECT ?batch ?gtin ?supplier ?emissionFactor ?corridor ?confidence ?source
WHERE {
  << ?batch sc:suppliedByOrganization ?supplier >>
      sc:emissionFactorKgCO2ePerKg ?emissionFactor ;
      sc:transportCorridor ?corridor ;
      sc:extractionConfidenceScore ?confidence ;
      prov:wasDerivedFrom ?source .
  OPTIONAL { ?batch sc:gs1GTIN ?gtin . }
}
ORDER BY DESC(?emissionFactor)
```

---

## 8. Transactional Data Governance (W3C SHACL Gatekeeper)

In production GraphDB deployments, **W3C SHACL** shapes loaded into `<http://rdf4j.org/schema/rdf4j#SHACLShapeGraph>` act as a transactional firewall that rejects non-compliant supplier data at commit time before it can pollute the Digital Product Passport registry:

```turtle
@prefix sc:  [http://neurozeljko.org/ontologies/supply-chain-esg#](http://neurozeljko.org/ontologies/supply-chain-esg#) .
@prefix sh:  [http://www.w3.org/ns/shacl#](http://www.w3.org/ns/shacl#) .
@prefix xsd: [http://www.w3.org/2001/XMLSchema#](http://www.w3.org/2001/XMLSchema#) .

sc:ESGCertificateGatekeeperShape a sh:NodeShape ;
    sh:targetClass sc:ESGAuditCertificate ;
    sh:property [
        sh:path sc:certificateValidUntil ;
        sh:minCount 1 ;
        sh:datatype xsd:date ;
        sh:minInclusive "2026-12-11"^^xsd:date ;
        sh:severity sh:Violation ;
        sh:message "EU ESPR DPP BLOCKED: Supplier ESG Audit Certificate is expired."
    ] .

sc:GS1BatchComplianceShape a sh:NodeShape ;
    sh:targetClass sc:TraceableBatchEntity ;
    sh:property [
        sh:path sc:gs1GTIN ;
        sh:minCount 1 ;
        sh:pattern "^[0-9]{14}$" ;
        sh:severity sh:Violation ;
        sh:message "GS1 COMPLIANCE VIOLATION: Every traceable batch must carry a valid 14-digit GS1 GTIN."
    ] .
```

---

## 9. Repository Structure & Reproduction Guide

```text
supply-chain-gs1-esg-kg/
├── ontology/
│   └── supply-chain-dpp.ttl              # Complete OWL 2 RL + SWRL ontology & materialized ABox
├── graphdb-multi-tier-provenance.png     # GraphDB Workbench visual proof of transitive inference
└── README.md                             # Architectural specification & SPARQL/SHACL reference
```

### Quickstart in Ontotext GraphDB
1. Create a new GraphDB repository (`supply-chain-dpp`) with **Ruleset** set to **`OWL2-RL (Optimized)`** and **Enable SHACL validation** checked.
2. Import `ontology/supply-chain-dpp.ttl` via **Import $\rightarrow$ User data**.
3. Open **Explore $\rightarrow$ Visual graph** and inspect `http://neurozeljko.org/ontologies/supply-chain-esg#PROD_AI_NODE_001` to explore the transitive multi-tier provenance chain.

---

**Author:** Željko Popov ([`@neurozeljko`](https://github.com/neurozeljko)) — Semantic Web & Knowledge Graph Engineer
