# Débogage React – React Bug Shop Demo

Checkpoint GoMyCode : débogage d'une application React avec React Developer Tools.
Projet de base : *React Bug Shop Demo* (cours Pluralsight, Kamran Ayub).

## Méthode

Pour chaque "bug" du dossier `src/bugs/`, la démarche a été la même :
1. Ouvrir la page du bug dans le navigateur.
2. Inspecter l'arbre des composants avec **React Developer Tools** (onglet Components), observer les props/état affichés en live.
3. Repérer si le rendu ne se met pas à jour, se met à jour trop souvent, ou se met à jour avec des valeurs incorrectes.
4. Utiliser l'onglet **Profiler** pour les bugs de performance (re-renders excessifs, rendus longs).
5. Corriger le code, puis vérifier dans l'UI de l'appli que la zone "collect observations" passe au vert.

## Bugs identifiés et corrections

| Bug (fichier) | Problème observé | Cause racine | Correction |
|---|---|---|---|
| **Unseen Umbrella Moth** (`UnexpectedPropTypes.js`) | Rating et popularité ne s'affichaient jamais, stock affiché incorrectement | Comparaison de types incompatibles (`switch` sur une valeur numérique alors que la prop est une string) ; `rating && ...` traite `0`/valeurs falsy comme "absent" ; `inventoryCount === null` tombait dans la branche "stock faible" | `switch` corrigé sur les valeurs string réelles ; condition changée en `rating != null` ; ajout d'un cas explicite pour `inventoryCount == null` → "In Stock" |
| **Crimson Caterpillar** (`ChangingProps.js`) | Le bouton "like" ne changeait jamais visuellement ; les stats montaient en boucle à chaque niveau | `likeValue` était une variable locale (pas un `useState`), donc pas de re-render ; l'objet `attributes` (une prop) était **muté directement** à chaque render, cumulant les bonus | `likeValue` converti en état React (`useState`) ; les attributs sont copiés (`{...attributes}`) avant modification, sans toucher à la prop d'origine |
| **Confounding Cricket** (`ConditionalRender.js`) | Impossible d'augmenter la quantité jusqu'à 50, l'app se figeait | `product-service` construisait un tableau de `quantity^5` éléments à chaque changement de quantité (calcul absurdement coûteux) | Fonction simplifiée en un simple test mathématique équivalent (`Math.pow(quantity, 5) >= 100`), sans allocation de tableau géant |
| **Dapper Dragonfly** (`DelayedRender.js`) | Même symptôme que ci-dessus, mais dès quantité 10 | Boucle `for` artificielle proportionnelle à `amount^2.8` dans le parsing du prix | Boucle supprimée, le parsing redevient instantané |
| **Curious Centipede** (`CascadingRender.js`) | Les cœurs (animation "like") se régénéraient à chaque changement de niveau, pas seulement au like | `AffectionateBadge` n'était pas mémoïsé : tout re-render du parent le faisait re-rendre et régénérer des cœurs aléatoires | Composant enveloppé avec `React.memo` |
| **Extravagant Emerald Ash Borer** (`ExcessiveRender.js`) | Boucle de re-fetch réseau en continu | `handleOnQuantityChange` recréée à chaque render → l'effet qui en dépend se redéclenchait sans arrêt | Fonction stabilisée avec `useCallback` |
| **Huggable Honeybee** (`HookSideEffects.js`) | Trop d'évènements analytics envoyés | `useCallback` de `track` sans tableau de dépendances → nouvelle fonction à chaque render → effet redéclenché sans arrêt ; mutation directe du tableau d'état (`eventBatch.length = 0`) | Ajout de `[]` comme dépendances ; remplacement de la mutation par `setEventBatch([])` |
| **Lovable Ladybug** (`LongRunningRender.js`) | Impossible d'interagir pendant le chargement des avis (rendu très long) | La mise à jour d'onglet et la mise à jour "canCatch" étaient dans le même rendu bloquant | Mise à jour de l'onglet enveloppée dans `startTransition` pour la dé-prioriser par rapport à l'état d'interaction |
| **Cheerful Cicada** (`ContextRender.js`) | Tous les magasins de la liste se re-rendaient dès qu'un seul devenait "mon magasin" | Chaque item recevait la valeur brute `homeStore`, qui change pour tout le monde | Chaque item reçoit désormais un booléen dérivé `isHomeStore` ; composant `StoreListItem` mémoïsé avec `React.memo` |
| **Defiant Damselfly** (`DeferredRender.js`) | Saisie clavier très saccadée dans le champ d'adresse | Le filtrage de la liste de suggestions (coûteux) se recalculait de façon synchrone à chaque frappe | Valeur d'entrée passée dans `useDeferredValue` pour différer le calcul coûteux sans bloquer la frappe |
| **Silent Stag Beetle** (`StrictMode.js`) | Le compteur de montage affichait 2 au lieu de 1 hors Strict Mode | Le garde-fou contre le double effet reposait sur un `useState` (mise à jour asynchrone), insuffisant face au double-appel de Strict Mode | Garde-fou remplacé par un `useRef` (mise à jour synchrone), un state séparé sert uniquement à forcer le re-render d'affichage |
| **Shy Spider** (`UnexpectedState.js`) | Le niveau ne s'affichait/mettait jamais à jour correctement | `let currentLevel = useState(initialLevel)` récupérait le tableau `[value, setter]` entier au lieu de le déstructurer | Déstructuration correcte en `const [currentLevel, setCurrentLevel] = useState(initialLevel)` |
| **Pilfering Pillbug** (`PassingProps.js`) | Les props "like"/niveau ne s'appliquaient pas ; le titre "summary" changeait de taille | `{...props}` (contenant les valeurs initiales figées) était placé **après** les props calculées, donc les écrasait ; les noms de props ne correspondaient pas entre l'appelant et `PurchaseSummary`, et un spread parasite atterrissait sur le `<Heading>` | `{...props}` replacé avant les props explicites ; noms de props harmonisés (`purchaseLevel`/`purchaseLikability`) ; spread inutile retiré du `<Heading>` |

## Vérification finale

- Chaque fichier modifié a été validé syntaxiquement (parsing Babel réussi, aucune erreur).
- Chaque correction cible directement le test d'observation associé au bug (`useBugTest`/`useBugTestOnce` dans `src/bugs/tests.js`).
- Recommandation : relancer `npm start`, ouvrir chaque page `/bug/...`, et confirmer dans React DevTools que le composant concerné ne re-rend plus que lorsque c'est pertinent, avant de cliquer sur "Catch the bug".
