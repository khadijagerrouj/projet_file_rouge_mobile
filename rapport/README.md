# Rapport — WORKORA

Ce dossier contient le rapport de conception et ses chapitres sources. Le rapport consolidé est `rapport-final.md` ; les chapitres individuels se trouvent dans les sous-dossiers nommés par section.

## Organisation

- `skeleton.md` définit l'ordre du rapport.
- Les dossiers de section contiennent les chapitres Markdown.
- `rapport-final.md` est le rapport consolidé généré depuis les chapitres.
- `build_rapport.py` assemble les fichiers de section selon sa structure configurée.
- `../presentation/presentation.md` contient le support de présentation.
- `../sprint-0/docs/` regroupe le cadrage, l'analyse, la vision produit et la conception.
- `../sprint-0/scrum/product-backlog.md` regroupe les histoires d'utilisateur proposées.
- `../sprint-0/sprints/` contient la revue documentaire et les actions à poursuivre.

## Générer un rapport

Depuis le dossier `rapport/`, exécuter :

```powershell
python build_rapport.py
```

Le script cible `rapport-final.md` et crée une sauvegarde si cette sortie existe déjà.

## Principes de mise à jour

- Modifier les fichiers de chapitre dans leur dossier, puis reconstruire le rapport.
- Vérifier les liens et chemins d'images après la compilation.
- Les choix techniques et les parcours du rapport sont des propositions tant qu'ils ne sont pas confirmés par le code ou par l'équipe.
- Ne pas présenter une fonctionnalité comme réalisée sans validation de son implémentation.
