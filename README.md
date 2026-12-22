# Vélib’ sous tension – Sujet A
Projet pédagogique — Die POTE

Prédiction du risque de moins de deux vélos disponibles à 30 minutes, pour les 80 stations étudiées.
Le notebook est exécutable de haut en bas dans VS Code/Jupyter. Le test est chronologique et réservé à l'évaluation finale du modèle sélectionné sur la validation.

## Reproduction
1. Télécharger le fichier d'origine : https://docs.ambroise.cloud/velib/velib-2026-10-08.csv.gz
2. Le placer dans le même dossier que le notebook, sans le versionner. MD5 attendu pour le fichier compressé : `02ab1e3fdac10579e4ce93d1540a5dc7`.
3. Créer un environnement et installer les dépendances :
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```
4. Dans VS Code, sélectionner le noyau de l’environnement puis exécuter toutes les cellules.

## Données et licence
Données Vélib’ Métropole – Paris Data, collecte et fichier figé distribués par Christophe Ambroise (8 octobre 2026), sous Open Database License (ODbL).
Les données ne sont pas incluses. Avant publication, les auteurs doivent confirmer la proposition de licence MIT du code (LICENSE.txt), remplacer la mention éventuelle de co-auteur par les noms exacts et valider les membres/nom du groupe.
Le dossier contient le notebook exécuté, les résultats synthétiques et les supports de restitution. Aucun dépôt n'a été publié.

## Points de discussion
Ne pas utiliser les données futures dans X. Y est calculé avec une observation de la même station à +30 min, tolérance d'une minute. Les observations fermées ou incohérentes et les cibles indisponibles sont écartées.
Ne pas confondre risque de rupture de stock et fermeture. Les performances sont conditionnelles à la population retenue, sur les dates de test.

Contrôle final : MD5 du fichier officiel compressé vérifié. Le CSV transmis est identique octet pour octet au CSV extrait du fichier officiel (SHA-256 : 7b942941a95314511c51993a0b9df65b89bf100ae1c6c522ca12d9ca3e2ebba7).
