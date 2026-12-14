# Mati Brain est retiré

Le service a fermé le 24 novembre 2026. Ce catalogue est vide. Les anciens paquets ne fonctionnent plus. Les méthodes internes de Mati se consultent dans le WikiMati de ClickUp avec les accès de chaque membre.

## Retirer le plugin

Ferme les sessions en cours après avoir sauvegardé ton travail. Utilise seulement la commande de l’application dans laquelle tu avais installé le plugin.

### Codex

```sh
codex plugin remove mati-brain@mati
```

### Claude Code

```sh
claude plugin uninstall mati-brain@mati --keep-data
```

Si tu avais ajouté manuellement le connecteur Mati Brain, retire cette entrée des paramètres de ton assistant. Ouvre ensuite une nouvelle session et vérifie que l’avertissement a disparu.

Les versions précédentes restent dans l’historique du dépôt pour consultation.
