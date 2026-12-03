# PoE App

Application de bureau perso (Tauri + Svelte) pour Path of Exile 1 et 2 : prix,
builds, craft, leveling, et un overlay affichable par-dessus le jeu.

Le récap complet du brainstorm (fonctionnalités, décisions, ordre des versions) est
dans le projet Claude « Robrun app » : `poe-app-recap-brainstorm.md`.

## Organisation du code

- `src/commun/` : tout ce qui sert aux deux jeux (accueil et choix du jeu, réglages,
  raccourcis, overlay, mises à jour, nouveautés).
- `src/poe2/` : ce qui est propre à Path of Exile 2 (onglets, plus tard moteur de
  craft, données de mods…). **On commence par PoE 2.**
- `src/poe1/` : même chose pour Path of Exile 1, plus tard.
- `src-tauri/` : partie Rust (fenêtres, overlay, raccourcis globaux, mises à jour).

Chaque jeu décrit ses onglets dans son `index.ts`. Un onglet sans vue s'affiche grisé
(« À venir ») jusqu'à sa version.

## Règles à respecter (GGG)

- Une touche = une action. L'appli ne touche jamais au jeu : pas de lecture d'écran,
  pas d'envoi de touches en boucle, pas de lecture des fichiers du jeu.
- Lire un objet copié avec Ctrl+C est autorisé (comme Awakened PoE Trade).
- Mettre le jeu en **plein écran fenêtré** pour que l'overlay s'affiche par-dessus.

## Raccourcis

Tous modifiables dans **Réglages → Raccourcis** (par défaut : Alt+O pour afficher
l'overlay, Alt+L pour le déplacer). Pour ajouter une action, l'ajouter à `ACTIONS`
dans `src/commun/shortcuts.svelte.ts` : elle apparaît automatiquement dans les Réglages.

## Développer

```powershell
npm install
npm run tauri dev
```

Mises à jour automatiques et publication des versions : voir `docs/mises-a-jour.md`.
