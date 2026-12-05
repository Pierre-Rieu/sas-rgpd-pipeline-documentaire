# Sas RGPD & Pipeline de Tri Documentaire Gouverné (PoC)

## 1. Posture & Intention du projet
Je suis technicien patrimoine et données, passionné par l'automatisation des processus métiers et l'assistance par IA.
Ce projet est un **Proof of Concept (PoC)** conçu pour répondre à un frein concret observé sur le terrain : **comment exploiter et trier des flux documentaires avec l'IA sans jamais exposer de données nominatives (RGPD) ?**

Le code a été généré sous mon pilotage fonctionnel via une IA (LLM) encadrée par des règles strictes d'architecture et de traçabilité.

## 2. Architecture du flux (4 étapes locales)
1. **Ingestion (`data_brut/`) :** Simulation de 15 documents administratifs et logistiques (Bons de livraison, Factures, Commandes, Litiges, Avoirs) contenant des données personnelles fictives.
2. **Sas RGPD local (`sas_rgpd.py`) :** Pseudonymisation déterministe (empreinte SHA-256 tronquée) des noms et masquage strict des numéros de téléphone avant toute analyse. Isolation de la table de correspondance dans un coffre local (`coffre_rgpd/registre_PRIVE.csv`) exclu de tout partage.
3. **Structuration JSON & Human-in-the-loop (`structurer_json.py`) :** Conversion en JSON strict et séparation automatique :
   - `flux_valide_auto.json` : Dossiers conformes (`OK` et montant entre 0 et 1 000 €).
   - `file_revue_humaine.json` : Anomalies bloquées pour validation humaine (`LITIGE`, `A_VALIDER`, montant > 1 000 € ou avoir négatif).
4. **Livrables de pilotage (`generer_livrables.py`) :** Génération d'un export Excel (`export_revue_humaine.csv`) et d'un tableau de bord visuel (`tableau_bord_rgpd.html`).

## 3. Méthodologie de gouvernance IA
Pour éviter les scripts monolithiques ou les erreurs silencieuses, chaque génération de code suit un **cadrage strict** :
- **Modularité :** Découpage en micro-scripts autonomes (< 70 lignes) pilotés par un lanceur unique (`patcher.py`).
- **Portabilité :** Utilisation systématique de `pathlib` sans indexation fragile.
- **Traçabilité :** Journalisation des anomalies techniques dans une base SQLite dédiée (`error-log.db`) et suivi d'avancement dans un journal de continuité (`Save.txt`).

## 4. Limites actuelles & Axes d'amélioration (assumés)
- **Format d'entrée :** Ce prototype traite des fichiers texte structurés clé-valeur. *Prochaine étape (Projet 2) : brancher un extracteur multi-formats (Word, PDF, Excel) avec interface visuelle de Data Mapping par glisser-déposer.*
- **Sécurité du coffre RGPD :** Le registre de correspondance est actuellement un CSV isolé en local. *En environnement de production, cette table doit être chiffrée (AES) et séparée physiquement de la base métier.*
