# ⚖️ Juris Sensus AI | Moteur E-Discovery & Analyse Sémantique Souveraine

## 🎯 Aperçu de la Solution

![Juris Sensus AI - LegalTech NLP Engine Showcase](./juris-sensus-showcase.png)

*Figure 1 : Visualisation de la plateforme Juris Sensus AI. De l'ingestion d'archives hétérogènes à la restitution de preuves sémantiques exploitables, en exécution 100% locale.*

> *🇺🇸 A sovereign NLP and forensic analysis engine for legal and HR investigations: semantic audit of massive document corpora, running fully offline.*
> *🇫🇷 Un moteur d'investigation légale (E-Discovery) automatisant l'audit sémantique de corpus documentaires massifs, en exécution locale et souveraine.*

*(🔒 Note : Le code source et le corpus sont privés. Ce dépôt documente l'architecture logicielle, les choix de conception et les résultats de performance mesurés.)*

---

## 📉 1. Le Problème Métier (Business Context)

Les directions juridiques, les équipes d'audit et les DRH font face à des volumes massifs de correspondances lors d'enquêtes de conformité (fraudes, litiges, risques psychosociaux).

* **Le coût de l'audit manuel :** isoler des signaux faibles dans des milliers de documents hétérogènes prend des semaines, et l'attention humaine se dégrade sur la durée.
* **Le risque de sécurité :** externaliser des documents sensibles vers des LLM publics expose l'organisation à des violations du RGPD et à la perte du secret des affaires. Pour beaucoup de corpus, le cloud n'est simplement pas une option.

**La contrainte de départ n'était pas la performance — c'était la souveraineté.** Le corpus traité ne pouvait pas quitter la machine. Toute l'architecture en découle.

---

## 💡 2. La Solution (Product Vision)

Un moteur d'investigation local qui ingère des archives brutes et les fait passer au crible d'algorithmes spécialisés, avec restitution dans un tableau de bord interactif.

* **Proposition de valeur :** donner à un investigateur une cartographie sémantique de son corpus, sans qu'un seul document ne sorte de son poste (Zero Data Leak).
* **Modules d'investigation :**
  * 🕵️ **Détection de fraude (`analyze_fraud_emails.py`)** — croisement des communications avec des bases SQL pour isoler les incohérences factuelles.
  * 🧠 **Analyse comportementale (`detect_insidious_attacks.py`)** — identification de schémas de communication hostile et de risques psychosociaux.
  * ⏱️ **Audit de cohérence (`analyze_inconsistencies.py`)** — repérage des contradictions factuelles ou temporelles.

---

## 🏗️ 3. Architecture du Système & Pipeline Forensique

Le système s'exécute sur une machine locale standard et orchestre plusieurs moteurs d'analyse vers une interface Streamlit.

```mermaid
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
```

**Le choix d'architecture structurant :** un filtre lexical haute vitesse en amont du NLP. Passer 3 600 documents au Zero-Shot directement serait ruineux en temps de calcul sur une machine contrainte. Le préfiltre réduit le volume soumis aux modèles lourds d'un ordre de grandeur — c'est ce qui rend l'exécution locale viable.

---

## 🚀 4. Performance (Résultats Mesurés)

Le système a été développé et validé sur un **corpus réel** — documents authentiques, hétérogènes et non structurés, avec un enjeu d'investigation concret. Ce n'est pas un dataset public nettoyé.

| Indicateur | Valeur | Nature |
|---|---|---|
| Volume traité | **3 609 documents complexes** | Mesuré |
| Temps de traitement complet | **< 4 heures** | Mesuré |
| Documents critiques extraits et catégorisés | **~650** | Mesuré |
| Environnement d'exécution | **16 Go RAM, 100% local, zéro appel API** | Mesuré |
| Baseline lecture humaine | **~3 semaines** | ⚠️ **Estimée** (temps de lecture unitaire × volume) |

**Précision méthodologique :** les 4 heures sont chronométrées. Les 3 semaines sont une baseline estimée à partir d'un temps de qualification unitaire par document — aucun audit humain n'a été mené en parallèle pour la valider. Le rapport entre les deux est donc un **ordre de grandeur assumé**, pas une mesure contrôlée.

---

## 🎯 5. Portée & Limites

**Ce que ce projet démontre :**
* La conception d'un pipeline NLP de bout en bout, de l'ingestion brute à la restitution décisionnelle.
* La capacité à faire tourner de la classification sémantique sous contrainte matérielle forte, sans dépendance cloud.
* Un choix d'architecture dicté par une contrainte de confidentialité réelle, pas par une préférence technique.

**Ce que ce projet ne démontre pas :**
* Un déploiement contractualisé chez un client externe, avec SLA, recette et support.
* Une validation sur plusieurs corpus de natures différentes — les performances sont établies sur un seul corpus.

---

## 🛠️ 6. Stack Technique

* **IA / NLP :** Zero-Shot Classification (mDeBERTa-v3, Hugging Face), optimisée pour la sémantique juridique et RH francophone.
* **Pipeline & Data Prep :** Python 3.x, scripts d'ingestion (PST, extraction SQL, PDF).
* **Frontend & Visualisation :** Streamlit, dashboards interactifs.
* **Restitution :** génération automatisée de rapports (Markdown / PDF).

---

## 👤 Auteur

**Oumar Fodé Kebe** — *Senior Data Product Manager*
> Gouvernance data et IA appliquée. Je transforme des systèmes data complexes en produits décisionnels fiables.

[Portfolio](https://oufoke.github.io/) · [LinkedIn](https://www.linkedin.com/in/oumarfodek/)
