# Site du Kollectif Kollisions

Site statique construit avec [Hugo](https://gohugo.io). Voir le site en local :

    hugo server        # version « extended », puis ouvrir http://localhost:1313

- `content/evenements/` : un fichier par date. L'agenda et la rétrospective se remplissent tout seuls selon la date.
- `content/creations/` et `content/publics/` : un fichier par projet, ajouté automatiquement à la page de sa rubrique.
  Dans le texte, la seconde colonne commence au deuxième intertitre (`##`).
- `content/partenaires/`, `content/lequipe.md` et les autres pages.
- `assets/media/` : photos, redimensionnées automatiquement à la construction.
- `.pages.yml` : formulaires d'édition pour Pages CMS.
- `assets/fonts/` : polices libres (licence SIL OFL, textes joints), choisies pour leur ressemblance avec la charte :
  Kodchasan pour les titres (All Round Gothic), Wix Madefor Text pour le texte (Avenir).
- `layouts/`, `assets/css/` : mise en page et styles (couleurs de la charte en haut de `site.css`).

## Publication

`.github/workflows/publication.yml` construit et publie le site sur GitHub Pages à chaque modification
de la branche `main`, et chaque nuit pour faire passer les événements terminés de l'agenda à la rétrospective.

GitHub suspend la publication de nuit après 60 jours sans modification du dépôt : la réactiver dans l'onglet
« Actions ». Une modification du site publie toujours, même dans ce cas.
