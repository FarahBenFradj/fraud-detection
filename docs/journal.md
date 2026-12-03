# Journal de bord, projet détection de fraude (v2)

## Modèle d'entrée
### Date : ____
- Objectif de la séance :
- Ce que j'ai fait :
- Commandes importantes :
- Captures prises (noms de fichiers) :
- Problèmes rencontrés et solutions :
- Décisions prises (et pourquoi) :
- À faire ensuite :

## 2026-11-25, Phase 0 : préparation
- Dépôt GitHub créé (privé), baseline v1 taguée `v1-baseline`, branche `v2-innovation`.
- Captures : P0-01-github-repo.png, P0-02-git-log.png, P0-03-docker-ps.png
- Remise à zéro de v2 : anciens scripts rangés dans v1_baseline/, dossiers src/, docs/, captures/ créés.
- Vérification sécurité : .env.example ne contient aucun vrai secret, .env n'est pas suivi par Git.
- Prochaines captures : P0-04-wsl-version, P0-05-kibana-connecte, P0-06-env-example.

## 2026-11-26, Phase 4 : données
- Script src/explore_dataset.py : résumé chiffré + 2 graphiques par dataset.
- ULB explorée : résumé dans docs/datasets/ulb_resume.json, graphiques P4-ulb-desequilibre et P4-ulb-montants.
- Capture : P4-01-ulb-resume.png.
- Dataset candidat 2 : données simulées du Handbook (téléchargées dans data/handbook_raw, hors Git).
- Handbook (données simulées) : un fichier .pkl par jour, convertis en un CSV avec src/convert_handbook.py. Sécurité : un pickle peut exécuter du code, conversion faite une seule fois depuis le dépôt officiel de l'ULB.
- Captures : P4-02-handbook-colonnes.png, P4-03-handbook-resume.png.

## 2026-12-03 : perte du topic Kafka
- Problème : après redémarrage de Docker, la liste des topics était vide (offsets introuvables).
- Cause probable : Kafka n'avait pas de volume, ses données étaient dans le conteneur. Cause exacte à confirmer (conteneur non recréé).
- Correction : volume kafka_data monté sur /var/lib/kafka/data (KAFKA_LOG_DIRS). Test avec docker compose down puis up : offsets conservés.
