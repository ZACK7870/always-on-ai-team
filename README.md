# Always-On AI Team

*A copy-paste prompt that sets up a small, always-on AI team with Claude Code on Ubuntu. The prompt is written in French.*

Un prompt à coller dans Claude Code, sur Ubuntu, pour installer une petite équipe IA permanente : un Directeur à qui vous parlez, même depuis votre téléphone, et des managers qui travaillent et se relisent.

**Il n'impose ni métier ni outil.** Vous dites ce que vous faites et ce que vous utilisez, et l'IA s'adapte. Le prompt s'occupe surtout de ce qui est technique : préparer la machine, garder les sessions ouvertes jour et nuit, retrouver la bonne conversation après un redémarrage, tenir une mémoire, surveiller, sauvegarder et protéger les clés.

Ses règles viennent d'erreurs réelles : questions reposées, conversations perdues au redémarrage, forfait vidé trop vite, « fait » qui n'était pas prouvé.

## Installation

1. Il faut un Ubuntu qui reste allumé (ordinateur, serveur ou WSL) et votre propre abonnement Claude, avec Claude Code.
2. Dans un terminal :

```
curl -fsSL https://claude.ai/install.sh | bash
mkdir -p ~/equipe && cd ~/equipe && claude
```

3. Connectez-vous, puis collez tout le contenu de [PROMPT.md](PROMPT.md).
4. Répondez aux questions. Rien n'est installé avant votre « oui ».

## À savoir

- Ne collez jamais un mot de passe ni une clé dans la conversation.
- Une équipe permanente consomme beaucoup de forfait. Commencez avec deux managers.
- Aucun outil payant n'est nécessaire en plus de l'abonnement Claude. Vous branchez ceux que vous voulez, quand vous voulez.
- Vous restez responsable de ce que l'équipe publie, dépense ou envoie.
- Projet indépendant, sans lien avec Anthropic.

## Licence

[MIT](LICENSE) : réutilisation libre, sans garantie.
