# Market Sizing & Operational Cost Model

## 1. Target Customer Segments & Sales Cycles

| Customer Segment | Operational Use Case | Monetization Model | Procurement / Sales Cycle |
|---|---|---|---|
| **Residential Welfare Associations (RWAs) & Gated Communities** | Pre-monsoon resident registry, internal warden coordination, hyper-local boat/volunteer dispatch. | Annual Site Preparedness Subscription (per-gate / per-tower). | 2–4 Weeks (Society committee approval). |
| **Higher Education Campuses, Hospitals & Industrial Parks** | Campus emergency evacuation plans, critical ICU / ventilator transport continuity, dormitory safety. | Annual Facility Resilience Licence. | 4–8 Weeks (Safety audit budget). |
| **Municipal Disaster Authorities (GCC / District Collectors)** | Ward-level control room dispatch co-pilot, multi-agency resource allocation, real-time replanning. | Annual Zonal / Ward Software Licence + Integration. | 3–6 Months (Government tendering / pilot validation). |
| **Disaster Response NGOs & CSR Foundations** | Field volunteer routing, accessible aid kit distribution, relief camp matching. | Subsidized or CSR-Sponsored Community Deployments. | 1–3 Months (Grant / CSR cycle). |
| **Reinsurance & Property Insurers (Future Horizon)** | Post-incident verifiable response audit trails, rapid claims verification, risk mitigation certification. | Per-incident evidence package fee. | Strategic pilot integration. |

## 2. Prototype Unit Economics (Monthly Cloud Run-Rate)

| Component | Architecture & Provider | Prototype Load Assumption | Estimated Monthly Cost (INR) |
|---|---|---|---|
| **Core Compute & Geospatial Database** | Small Cloud VM (1 vCPU, 2 GB RAM) + PostgreSQL / PostGIS | Baseline control room deployment | ₹800 – ₹1,500 |
| **Speech-to-Text Pipeline** | Regional STT endpoint / Whisper Small API | 500 emergency voice dispatches/month | ₹500 – ₹1,000 |
| **Need Extraction LLM** | Structured JSON schema extraction via fast-inference API | 2,000 distress messages/month | ₹1,000 – ₹2,000 |
| **Map Tiles & Geocoding** | OpenStreetMap Nominatim / self-hosted tile cache | Low-latency local caching | ₹0 – ₹500 |
| **Total Monthly Prototype Run-Rate** | | | **₹2,300 – ₹5,000** |

## 3. Municipal Deployment Architecture (Scale-Up)

At city or district scale, the cost profile shifts to:
- **Dedicated High-Availability VPC or On-Premise Air-Gapped Deployment**: Dedicated instances for GCC / SDMA emergency operations centers.
- **CAD & GIS Interoperability**: Direct API connectors into existing state GIS layers, emergency 112 / 1070 dispatch lines, and SACHET CAP broadcast hubs.
- **Drill & Ward Warden Training**: Monsoon preparedness simulations and offline tabletop exercise toolkits.
