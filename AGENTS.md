# AGENTS.md — DocuForge

## Point d'entrée

- Lire [README.md](README.md), `requirements.txt` et les services, contrôleurs et tests concernés. Vérifier le code réel : le README ne suffit pas à prouver la structure actuelle.
- Application Python locale Streamlit/Jinja2. Maintenir la séparation entre lecture/extraction, validation, rendu et interface; préserver les formats et noms de variables déjà supportés.
- Exécuter `python -m pytest` depuis la racine; smoke de l'interface via `streamlit run app/main.py` si nécessaire. Utiliser uniquement des modèles et données factices pour les tests.
- Ne pas commencer la V2 IA avant cadrage/validation, ni introduire de clés ou documents personnels. Ne pas présumer que des templates privés sont publiables.

## Référentiel transverse

Utiliser le [mode opératoire NexusPrincipia](https://github.com/Yrekk/NexusPrincipia/blob/main/docs/development/ai-development-operating-model.md), puis les références nécessaires depuis son [index développement](https://github.com/Yrekk/NexusPrincipia/blob/main/docs/README.md). Ce dépôt est privé : l'accès autorisé est nécessaire; ne pas prétendre avoir chargé une référence inaccessible. Les décisions et exceptions du projet restent dans ce dépôt.

## Règles de travail

- Vérifier le dépôt, la branche, le HEAD réel et l'état du checkout avant de modifier. Ne pas écraser les changements existants.
- Charger le README, le point de reprise, la tranche en cours et les décisions pertinentes; confronter les documents au code. Signaler les contradictions et les accès manquants.
- Le mainteneur décide des choix structurants et de l'acceptation de la tranche. Implémenter seulement le périmètre validé; poser une question pour un arbitrage qui change le contrat, pas pour chaque détail réversible.
- Exécuter les contrôles ciblés et les validations du projet; présenter le diff, les résultats effectifs et ce qui reste non vérifié. Mettre à jour la documentation de reprise lorsqu'un jalon change réellement.
- Respecter les branches et autorisations existantes; aucun merge, promotion, déploiement ou modification des données réelles sans accord explicite. Aucun secret, identifiant privé ou donnée personnelle dans les commits.

Ne pas reprendre une branche historique sans vérifier qu'elle correspond à la prochaine tâche.
