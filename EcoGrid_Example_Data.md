# WHIBE GreenTech Venture Desk 
## Startup Onboarding Data: Example "EcoGrid Analytics"

Dieses Dokument enthält beispielhaft ausgefüllte Daten (Mock-Data) für unser fiktives Startup **EcoGrid Analytics**, wie sie ein Gründer im Onboarding an WHIBE übermitteln würde. Diese Datenbasis speist das interaktive Dashboard.

---

### 1. Market & Strategy Data (Marktdaten)
**Welches Problem wird gelöst?**  
Industrielle Rechenzentren und Serverfarmen verbrauchen massive Mengen an Energie, oft verschwenderisch durch ineffiziente Kühlung und Auslastung. EcoGrid löst dies durch eine KI-gesteuerte Load-Balancing Software.

- **Marktgrößen-Schätzung:**  
  * TAM (Total Addressable Market): Globaler Markt für Data Center Software = **$4.2B USD**  
  * SAM (Serviceable Available Market): Cloud-Provider in der EU & UK = **$850M USD**  
  * SOM (Serviceable Obtainable Market): Tier-2 Rechenzentren DACH in Jahr 1-3 = **$15M USD**
- **Wettbewerb (Competitor Deck):**  
  * *GreenIT Systems:* Etabliert, aber sehr teuer und Fokus auf Hardware (schlecht skalierbar).  
  * *CoolGrid:* Fokus auf Wasserkühlung, keine Software-Integration.
- **Value Proposition:** Reduzierung der Server-Energiekosten um bis zu 22% bei gleichzeitig verlängerter Hardware-Lebensdauer (keine Hitzepeaks).
- **Zielgruppen-Definition (ICP):** CTOs & Facility Manager von mittelständischen Rechenzentren (5-50 Megawatt Kapazität) in der DACH-Region.

### 2. Financial & Business Model Data (Finanzkennzahlen)
**Geschäftsmodell:** B2B SaaS (Software-as-a-Service) mit einem gestaffelten Pricing-Modell nach verwalteten Server-Racks.

- **Aktuelle Burn Rate:** **$85.000 monatlich** (Hauptsächlich Gehälter für 4 Senior Devs & Cloud-Infrastruktur).
- **Aktueller Runway (Geldreserven):** **14 Monate** (Bis Q2 2027 ohne externes Kapital).
- **Projektionen (Base Case 3 Jahre):**
  * ARR (Annual Recurring Revenue) Jahr 1: $1.2M 
  * ARR Jahr 2: $4.5M
  * ARR Jahr 3: **$12.5M**
- **Unit Economics (Prognose):** 
  * CAC (Customer Acquisition Cost): $8.500 (B2B Sales Cycle ist lang, ca. 4-6 Monate).
  * LTV (Customer Lifetime Value): $142.000 (Ausgegangen von 5 Jahren Vertragslaufzeit bei niedriger Churn-Rate).

### 3. ESG & Impact Data (Nachhaltigkeits-KPIs)
- **Kern-Impact-Metrik:** Reduzierte Tonnen CO2-Äquivalente (CO2e) durch Stromeinsparung. *Prognose Jahr 3: **1.2M t CO2e reduziert bei Kunden***.
- **EU Taxonomy / Regulatorik:** Fällt unter "Climate Change Mitigation" (Artikel 10 der EU-Taxonomieverordnung). Das Produkt hilft Kunden direkt, ihre ESG-Reporting-Pflichten (CSRD) zu erfüllen.

### 4. Technical & Product Readiness (Produkt-Daten)
- **Produkt-Status-Quo:** MVP existiert. Proof-of-Concept läuft lokal, aber noch nicht multi-tenant-fähig in der Cloud.  
- **Technologie-Stack & IP:** Python/Rust für Core-Algorithmus, Kubernetes für Orchestrierung. Patent für den "Predictive Cooling Algorithm" ist in Deutschland eingereicht (Status: Pending).
- **Roadmap (nächste Schritte):**
  * *Q3 2026:* AWS Cloud-Integration abschließen (Phase 2 Deliverable).
  * *Q4 2026:* Launch Closed Beta mit 3 Pilotkunden.

### 5. Talent & Operations (Team-Daten)
- **Gründerprofile:**
  * *CEO (Lisa M.):* Ex-Siemens Energy, 8 Jahre B2B Enterprise Sales.
  * *CTO (David K.):* PhD in Machine Learning, 5 Jahre Lead Engineer bei AWS Cloud.
- **Hiring Plan:** Head of Marketing und 2 Sales Development Reps (SDRs) in Q4 benötigt.
- **Ressourcenanfrage an WHIBE ("Synergies Allocation"):** 
  * **40% WHIBE Capital:** Hilfe bei der Vorbereitung zur Series A (Financial Modeling).
  * **35% WHIBE Performance:** Übernahme der B2B-Leadgenerierung (LinkedIn / Ads), da eigenes Team fehlt.
  * **25% WHIBE MultiVerse:** Unterstützung bei der Cloud-Security-Zertifizierung (ISO 27001).

### 6. Risk Assessment (Risiko-Bewertung)
- **Risiko 1:** *Kundenakquise dauert zu lang (CAC > LTV)* -> **MED Impact**. Pilotkunden könnten abspringen.  
  *Mitigation:* Mit WHIBE Performance frühzeitig A/B-Testing im Marketing starten, um Sales Cycles zu beschleunigen.
- **Risiko 2:** *Hardware Supply Chain bei Kunden* -> **HIGH Impact**. Serverfarmen können wegen Chipmangel nicht bauen, ergo brauchen sie unsere Software nicht.  
  *Mitigation:* Fokus-Shift auf Bestandskunden-Optimierung statt auf neu gebaute Data Center.
- **Risiko 3:** *Talent Leakage (Seniors kündigen)* -> **MED Impact**.  
  *Mitigation:* Vesting-Schedule verfeinern, 15% ESOP (Employee Stock Ownership Plan) Pool für erste 5 Mitarbeiter aufsetzen.
