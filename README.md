# ⚖️ LegalTech E-Discovery Engine (V2.0) | Plateforme Forensique & Analyse Sémantique
## 🎯 Aperçu de la Solution

![Juris Sensus AI - LegalTech NLP Engine Showcase](./juris-sensus-showcase.png)

*Figure 1 : Visualisation de la plateforme Juris Sensus AI. De l'ingestion d'archives chaotiques à la prise de décision stratégique souveraine, avec mesure d'impact (ROI, Conformité, Urbanisation SI).*

> *🇺🇸 An advanced NLP and forensic analysis platform designed for Legal and HR departments to automate compliance audits and risk detection.*
> *🇫🇷 Une plateforme d'investigation légale (E-Discovery) conçue pour les directions juridiques et RH, automatisant l'audit de conformité et la détection de risques.*

*(🔒 Note : Étude de cas B2B. Ce dépôt présente l'architecture logicielle d'un Proof of Concept (PoC) orienté LegalTech. Les métriques présentées sont issues de jeux de données de test anonymisés simulés en environnement d'entreprise).*

---

## 📉 1. Le Problème Métier (Business Context)
Les cabinets d'avocats, les directions de l'Audit et les DRH font face à des volumes massifs de correspondances lors d'enquêtes de conformité (RPS, fraudes, litiges). 

* **Le défi des entreprises :** L'audit manuel d'archives de communication est coûteux et sujet aux biais cognitifs. Isoler des "signaux faibles" (fraudes dissimulées, harcèlement) dans des milliers de documents prend des semaines.
* **Le risque de sécurité :** Externaliser ces données ultra-sensibles vers des solutions Cloud (LLM publics) expose l'organisation à de graves violations du RGPD et à la perte du secret des affaires.

---

## 💡 2. La Solution (Product Vision V2.0)
Conception de l'**E-Discovery Engine V2**, un produit logiciel local et souverain qui permet aux enquêteurs d'ingérer des archives brutes et de les faire passer au crible d'une batterie d'algorithmes spécialisés.

* **La Proposition de Valeur :** Fournir aux investigateurs légaux un tableau de bord interactif pour naviguer dans les preuves sémantiques, tout en garantissant une exécution 100% locale (Zero Data Leak).
* **Modules Avancés d'Investigation :**
  * 🕵️‍♂️ **Détection de Fraude (`analyze_fraud_emails.py`) :** Croisement des communications avec des bases de données SQL pour isoler les malversations.
  * 🧠 **Analyse Comportementale (`detect_insidious_attacks.py`) :** Identification des schémas de risques psychosociaux (RPS) et communications hostiles.
  * ⏱️ **Audit de Cohérence (`analyze_inconsistencies.py`) :** Repérage des contradictions factuelles ou temporelles.

---

## 🏗️ 3. Architecture du Système & Pipeline Forensique

Le système est architecturé pour s'exécuter sur une machine locale standard, orchestrant plusieurs moteurs d'analyse vers une interface utilisateur (Streamlit).

````mermaid
graph TD
    subgraph sg1 ["1. Ingestion & Filtrage"]
        A[Archives: PST, SQL, PDF] -->|ingestion.py| B(Data Vault Central)
        B -->|prefilter.py| C{Filtre Lexical Haute Vitesse}
    end
    
    subgraph sg2 ["2. Moteurs d'Analyse Profonde (NLP)"]
        C -->|Documents Suspects| D[classify_emails.py : Zero-Shot AI]
        D --> E[Moteur Fraude & Preuves]
        D --> F[Moteur Audit RPS]
        D --> G[Moteur Incohérences Logiques]
    end
    
    subgraph sg3 ["3. Restitution (UI)"]
        E & F & G --> H[Dashboard Interactif : streamlit_app.py]
        H --> I[Rapports Forensiques : generate_reports.py]
    end
    
    style H fill:#f39c12,stroke:#fff,stroke-width:2px,color:#fff
    style D fill:#004494,stroke:#fff,stroke-width:2px,color:#fff
````

---

## 🚀 4. Performance & Benchmark (Données de Test)
Pour valider l'architecture de la V2, le système a été benchmarké sur un corpus de test représentatif d'un audit d'entreprise moyen :
* ⏱️ **Scalabilité :** Traitement d'un corpus de **3 609 documents complexes** en **moins de 4 heures** (contre une estimation de 3 semaines en lecture humaine).
* 🎯 **Précision :** Extraction et catégorisation automatique d'environ **650 documents critiques**, avec génération de la cartographie des preuves.
* 💰 **Souveraineté :** Exécution réussie en environnement contraint (Edge Computing sur 16 Go RAM), validant le modèle économique "Zéro coût d'API / 100% RGPD".

---

## 🛠️ 5. Stack Technique
* **Frontend & Visualisation :** `Streamlit` (UI de l'application), Dashboards interactifs.
* **Pipeline & Data Prep :** `Python 3.x`, scripts d'ingestion complexes (PST, extraction SQL).
* **Intelligence Artificielle :** Modèles *Zero-Shot Classification* (Hugging Face) optimisés pour la sémantique juridique et RH francophone.
* **Automatisation :** Génération de rapports légaux (Markdown/PDF).
```
