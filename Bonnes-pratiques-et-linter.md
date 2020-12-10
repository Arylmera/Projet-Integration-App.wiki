# Bonnes pratiques et linter

## Bonnes pratiques
- arborescence des fichiers claire
- noms des fichiers explicites
- noms des variables explicites
- commentaire des fonctions dans le code
- les fonctions privées commence par "_" (_maFonction())
- le state est utilisé pour refresh une vue, jamais le forceUpdate()
- Utilisation des mêmes éléments pour une homogénéité (TouchableOpacity et jamais Button, MaterialIcons et pas un autre type, ...)

## Linter
Utilisation de ESLint (npx eslint . --fix) comme linter pur avec les standard de React Native Community avec Prettier (Style du code) lancé avec la commande du linter.
### règles pour ESLint
### règles pour prettier

[ESLint](https://eslint.org/docs/user-guide/getting-started)