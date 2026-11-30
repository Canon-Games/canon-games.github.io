# AGENTS.md : Site Canon Games

Consignes pour tout agent qui travaille ici, quel que soit son fournisseur. Ce fichier est la source unique : un `CLAUDE.md` ou un `GEMINI.md` ne ferait qu'y renvoyer.

## Objectif
Le site public `https://canon-games.github.io/` (GitHub : `Canon-Games/canon-games.github.io`), publié par GitHub Pages depuis `main`.
Il porte les pages publiques de l'outil interne Asset Pipeline du studio : l'accueil, la politique de confidentialité et les conditions d'utilisation.

## Pile et commandes
HTML et CSS statiques, en anglais, sans construction ni dépendance : `index.html`, `privacy.html`, `terms.html`, `style.css` ; `.nojekyll` coupe Jekyll.
- Aperçu en local, puis ouvrir `http://localhost:8765/` : `py -3 -m http.server 8765`

## Règles propres à ce dépôt
- **Tout ce qui arrive sur `main` est publié**, ce fichier compris : rien de personnel, aucune adresse mail, aucun identifiant de compte ni chemin d'un poste de travail, dans une page comme dans ce fichier.
- **Branches** : une branche par changement, puis une pull request vers `main`. Jamais de push sur `main`, jamais de push forcé.
- **Les pages légales** (`privacy.html`, `terms.html`) engagent le studio : leur sens ne change qu'avec le oui du responsable du studio.

## Règles communes

- **Suppression** : Corbeille seulement, jamais de suppression définitive. Jamais `rm`, `del`, `Remove-Item` ni `git clean`.
- **Secrets** : aucun mot de passe, clé, jeton ni contenu d'un fichier de secrets (`.env` et semblables) n'est affiché, commité ou journalisé. On cite le nom de la variable, jamais sa valeur.
- **Hors du dépôt** : un agent ne lit, ne copie et ne déplace rien en dehors de ce dépôt pour y travailler.
- **Actions vers l'extérieur** : lire, trier, résumer et préparer un brouillon sont permis. Un paiement, une commande, une suppression définitive, un message ou un mail envoyé demandent le oui du responsable du studio, à chaque fois.
- **Règles du poste** : les consignes propres au poste de travail (journal des suppressions, relais entre deux sessions) ne sont pas dans ce dépôt public ; elles viennent des consignes du poste.
