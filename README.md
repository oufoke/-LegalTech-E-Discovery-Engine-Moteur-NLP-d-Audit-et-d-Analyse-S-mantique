# Juris Sensus — Trouver les documents qui comptent dans un corpus massif

> 🇫🇷 Pipeline NLP d'investigation documentaire (e-discovery) en exécution locale, conçu pour les corpus que l'on ne peut pas envoyer dans le cloud.
> 🇬🇧 A local-first NLP pipeline for document investigation (e-discovery), built for corpora that cannot leave the machine.

*(🔒 Code source et données non publiés. Ce dépôt documente l'architecture, les arbitrages et les limites du système.)*

---

## Le problème

Lors d'une enquête de conformité — fraude, litige, risques psychosociaux — il faut lire des milliers de documents pour en isoler quelques dizaines qui comptent. L'audit manuel coûte cher, et l'attention humaine se dégrade après quelques centaines de pages.

La réponse évidente serait d'envoyer le corpus à un modèle de langage hébergé. Sur des correspondances internes sensibles, ce n'est pas une option : c'est une sortie de données vers un tiers, avec les conséquences RGPD et de secret des affaires que ça implique.

Le problème réel n'est donc pas « comment classer des documents », mais **comment classer des documents sans que ces documents quittent la machine**.

---

## Ce que fait le système

Un pipeline en trois temps :

1. **Préfiltre lexical** — écarte rapidement la masse des documents sans intérêt, sur des critères peu coûteux.
2. **Classification zero-shot** — les documents retenus passent devant un modèle qui les rapproche d'étiquettes formulées en langage naturel.
3. **Restitution** — tableau de bord de navigation dans les documents retenus, et génération de rapports.

C'est un **outil de pré-tri avec relecture humaine**, pas un système de décision. Cette distinction est structurante et se retrouve dans toutes les limites listées plus bas.

### Le mécanisme, en clair

Une classification classique demande un corpus annoté : des milliers d'exemples étiquetés à la main, puis un entraînement. Le zero-shot supprime cette étape. On fournit au modèle un document et des étiquettes en langage naturel, et il indique laquelle correspond le mieux.

Le mécanisme sous-jacent est l'inférence d'implication : le modèle a été entraîné à juger si une phrase découle d'une autre. Le document sert de prémisse, chaque étiquette est transformée en hypothèse — « ce texte décrit un comportement hostile répété » — et le modèle note à quel point l'hypothèse découle du document.

**Le levier de performance principal n'est pas le modèle : c'est la formulation des étiquettes.** Écrire « RPS » ou décrire le comportement recherché en une phrase produit des résultats très différents. C'est une décision de conception, pas un réglage technique.

---

## Architecture

```mermaid
graph TD
    subgraph sg1 ["1. Ingestion & filtrage"]
        A[Archives: PST, SQL, PDF] -->|ingestion| B(Corpus local)
        B -->|prefilter| C{Filtre lexical}
    end

    subgraph sg2 ["2. Classification"]
        C -->|Documents retenus| D[Classification zero-shot]
        D --> E[Moteur fraude]
        D --> F[Moteur RPS]
        D --> G[Moteur incohérences]
    end

    subgraph sg3 ["3. Restitution"]
        E & F & G --> H[Tableau de bord]
        H --> I[Rapports]
    end
```

---

## Stack

* **Modèle** — mDeBERTa-v3, classification zero-shot par inférence d'implication, multilingue
* **Exécution** — locale, 16 Go de RAM, aucun appel d'API externe
* **Pipeline** — Python, scripts d'ingestion (PST, extraction SQL)
* **Interface** — Streamlit
* **Sortie** — rapports Markdown / PDF

---

## Décisions & arbitrages

*Section rétrospective : elle documente les choix faits pendant le projet et ce qu'ils ont coûté.*

### Exécution locale plutôt que cloud

**Contexte.** Corpus de correspondances sensibles.
**Décision.** Aucune sortie de données. Tout tourne sur une machine standard.
**Ce que ça coûte.** L'accès aux modèles les plus capables est fermé. Il faut un modèle compact, moins bon sur l'implicite — ce qui est précisément la faiblesse du système aujourd'hui.
**Alternative écartée.** API d'un fournisseur de modèles : meilleure qualité, mais la contrainte de confidentialité était non négociable, pas optimisable.

### Zero-shot plutôt qu'un modèle entraîné

**Contexte.** Pas de corpus annoté disponible, et l'annoter aurait coûté les semaines de lecture que le projet cherchait à supprimer.
**Décision.** Zero-shot, pour obtenir un premier résultat sans dépense d'annotation.
**Ce que ça coûte.** Des performances inférieures à ce qu'un modèle entraîné sur le domaine atteindrait, et des scores non calibrés.
**Suite logique, non réalisée.** Utiliser les sorties du système pour constituer un jeu annoté à moindre coût, puis entraîner dessus.

### Préfiltre lexical avant le modèle

**Contexte.** La classification est l'étape coûteuse ; la majorité des documents sont sans intérêt.
**Décision.** Un filtre lexical rapide en amont, le modèle ne traite que le reste.
**Ce que ça coûte.** Le filtre peut écarter un document pertinent formulé sans les termes attendus. C'est un arbitrage rappel contre coût, assumé en faveur du coût.

---

## Limites connues

* **Le système rate l'implicite.** Il attrape un sujet quand il est nommé. L'allusion, l'ironie, la menace enrobée lui échappent — or c'est souvent le signal faible que cherche une enquête. Les faux négatifs sont probablement concentrés là, c'est-à-dire au pire endroit.
* **Les scores ne sont pas des probabilités.** Le seuil de décision est calé empiriquement et se déplace dès qu'on reformule une étiquette. Deux formulations équivalentes ne donnent pas la même échelle.
* **Les classes rares produisent beaucoup de faux positifs.** Quand la cible est rare, même un bon taux d'erreur noie le signal sous le bruit.
* **Les documents longs sont segmentés.** La fenêtre du modèle est limitée ; un échange long doit être découpé, et le découpage peut casser le contexte qui portait le sens.
* **Le préfiltre est un point aveugle.** Ce qu'il écarte n'est jamais revu.

---

## Ce qui n'a pas été mesuré

Pas de précision, pas de rappel, pas de jeu de référence annoté à la main. Le chiffre avancé est un **gain de temps de traitement**, pas une performance de classification.

C'est la limite principale du projet, et elle explique le positionnement : sans mesure de précision, aucune décision ne peut s'appuyer sur ces sorties seules.

**Ce qu'il faudrait faire.** Annoter manuellement un échantillon de quelques centaines de documents, mesurer précision et rappel par classe, et publier le résultat quel qu'il soit.

---

## Difficultés rencontrées

* **La contrainte mémoire.** Faire tenir la chaîne complète sur 16 Go a dicté le choix du modèle et imposé le préfiltre. La contrainte matérielle a précédé le choix technique, pas l'inverse.
* **L'ingestion de formats hétérogènes.** PST, PDF, extractions SQL : le travail d'ingestion a représenté une part importante du temps, bien au-delà de ce qui était prévu.
* ⟪À COMPLÉTER⟫ *Ajouter ici la difficulté concrète que tu as réellement rencontrée sur la formulation des étiquettes — combien de versions, quel écart de résultat.*

---

## Volumétrie

⟪À TRANCHER⟫ *Une seule formulation doit survivre ici, sur le CV et sur le portfolio.*
Traitement de 3 609 documents en moins de 4 heures, contre plusieurs semaines de lecture humaine estimée.
*Préciser la nature du corpus : professionnel anonymisé, jeu public, ou corpus de test généré.*
