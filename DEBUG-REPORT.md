# 🐛 Rapport de Débogage – React DevTools

---

## 📋 Vue d'ensemble

Ce projet est une application React contenant des bugs intentionnels, conçue pour pratiquer le diagnostic et la correction d'anomalies à l'aide des **React Developer Tools** (onglets Components et Profiler).

### 🧩 Composants de l'application

| Composant | Description |
|-----------|-------------|
| **`Counter`** | Affiche un compteur qui s'incrémente automatiquement via `setInterval` et dispose d'un bouton `+1` |
| **`TodoList`** | Filtre une liste de tâches selon la saisie utilisateur |
| **`TodoItem`** | Affiche le titre d'une tâche individuelle |

---

## 🚀 Installation et exécution

```bash
npm install
npm start
```

> **💡 Note importante** : Une fois l'application lancée, ouvrir les DevTools du navigateur et accéder aux onglets **Components** et **Profiler** (extension React DevTools requise).

---

## 🔍 Méthodologie d'investigation

### 🧪 Onglet Components
- **Sélection des composants** : utilisation du pointeur d'inspection et navigation dans l'arborescence
- **Inspection des props et hooks** : analyse des états, effets et mémoïsations dans le panneau de droite
- **Modification en direct** : double-clic sur les valeurs dans **Hooks → State** pour tester les changements d'interface
  - Note : la modification des **props** (ex. : `start`) ne met pas à jour l'état créé avec `useState(start)`. Il faut soit modifier directement l'**état**, soit utiliser le bouton de **remontage** (icône circulaire) pour réinitialiser le composant
- **Navigation vers le code source** : lien "view source" dans la section **source**
- **Visualisation des mises à jour** : activation de l'option "Highlight updates" dans les paramètres des DevTools

### 📊 Onglet Profiler
- **Enregistrement des interactions** : saisie dans le champ de filtrage, clics sur le bouton `+1`
- **Analyse des vues Flamegraph et Ranked** : identification des composants qui effectuent un nouveau rendu et compréhension des raisons
- **Validation** : confirmation que les rendus sont causés par des changements d'état ou de props légitimes après correction

---

## 🔧 Problèmes identifiés et solutions

### 🐞 Bug #1 : L'auto-incrémentation du compteur n'était pas fiable

#### 📌 Symptômes
- Le compteur se comportait de manière incohérente ; l'intervalle ne reflétait pas toujours la valeur actuelle.

#### 🔎 Diagnostic (onglet Components)
- Le `useEffect` avait `[auto]` comme dépendance
- Le callback de l'intervalle référençait directement `count` → **closure obsolète** (stale closure)

#### ✅ Correction
Utilisation d'une **mise à jour fonctionnelle de l'état** dans l'intervalle pour toujours obtenir la valeur la plus récente. La dépendance `[auto]` reste alors sûre.

```diff
useEffect(() => {
  if (!auto) return;
  const id = setInterval(() => {
-   setCount(count + 1);
+   setCount((c) => c + 1);
  }, 1000);
  return () => clearInterval(id);
}, [auto]);
```

#### ✔️ Vérification
- ✓ Modification de **Hooks → State** en direct pour confirmer la réactivité de l'interface
- ✓ Observation d'incrémentations régulières toutes les secondes
- ✓ Le Profiler montre que seul `Counter` effectue un nouveau rendu à chaque tick

---

### 🐞 Bug #2 : Le filtrage ne fonctionnait pas dans TodoList

#### 📌 Symptômes
- La saisie dans le champ de filtrage n'avait aucun effet.

#### 🔎 Diagnostic (onglet Components)
- Le `useMemo` pour `filtered` avait un **tableau de dépendances vide** (`[]`), donc la valeur mémorisée ne se mettait jamais à jour lorsque `filter` ou `items` changeaient.

#### ✅ Correction
Ajout des dépendances correctes.

```diff
- const filtered = useMemo(() => {
-   return items.filter((t) =>
-     t.title.toLowerCase().includes(filter.toLowerCase())
-   );
- }, []);
+ const filtered = useMemo(() => {
+   return items.filter((t) =>
+     t.title.toLowerCase().includes(filter.toLowerCase())
+   );
+ }, [items, filter]);
```

#### ✔️ Vérification
- ✓ L'onglet Components montre que l'état `filter` change et que `filtered` est recalculé
- ✓ Le Profiler affiche des nouveaux rendus sur `TodoList` et uniquement sur les `TodoItem` concernés

---

### 🐞 Bug #3 : Les éléments de la todo-list apparaissaient vides

#### 📌 Symptômes
- La liste affichait des puces vides ou des lignes blanches.

#### 🔎 Diagnostic (onglet Components)
- Dans `TodoItem`, la prop **`title` était `undefined`**
- Le parent passait `text={t.title}` (nom de prop incorrect)

#### ✅ Correction
Passage de la prop avec le nom correct et utilisation d'une clé stable.

```diff
- {filtered.map((t, i) => (
-   <TodoItem key={i} text={t.title} />
- ))}
+ {filtered.map((t) => (
+   <TodoItem key={t.id} title={t.title} />
+ ))}
```

#### ✔️ Vérification
- ✓ L'onglet Components affiche `TodoItem` recevant `title: "..."`
- ✓ L'interface affiche correctement les titres

---

### 🐞 Bug #4 : Les clés instables causaient des problèmes potentiels de réordonnancement

#### 📌 Symptômes
- Risque de comportements étranges lors du filtrage.

#### 🔎 Diagnostic
- Les clés utilisées étaient des **indices de tableau** (`key={i}`)

#### ✅ Correction
- Passage à des **identifiants stables** (`key={t.id}`) — déjà inclus dans la correction ci-dessus

#### ✔️ Vérification
- ✓ Aucun avertissement React concernant les clés dans la console
- ✓ Identité cohérente des composants lors des filtrages

---

## 💡 Conseils d'utilisation des DevTools appliqués

- **Modification en direct de l'état** : Components → Hooks → double-clic sur la valeur → Entrée
- **Remontage** : en-tête de l'onglet Components → icône circulaire
- **Navigation vers le code source** : panneau de droite → lien **source**
- **Mise en évidence des mises à jour** : onglet Components → icône d'engrenage → activer "Highlight updates"
- **Profilage** : onglet Profiler → Démarrer → interagir → Arrêter → analyser

---

## 💻 État final du code (extraits clés)

```jsx
// Counter : callback d'intervalle corrigé
useEffect(() => {
  if (!auto) return;
  const id = setInterval(() => setCount((c) => c + 1), 1000);
  return () => clearInterval(id);
}, [auto]);
```

```jsx
// TodoList : dépendances du memo, clés et noms de props corrigés
const filtered = useMemo(() => {
  return items.filter((t) =>
    t.title.toLowerCase().includes(filter.toLowerCase())
  );
}, [items, filter]);

<ul>
  {filtered.map((t) => (
    <TodoItem key={t.id} title={t.title} />
  ))}
</ul>
```

---

## ✅ Liste de vérification

- [x] Le compteur s'incrémente toutes les secondes et répond au bouton `+1`
- [x] Le filtrage réagit instantanément et correspond à la saisie
- [x] `TodoItem` affiche le texte correct, sans espaces vides
- [x] Aucun avertissement concernant les clés dans la console
- [x] Profiler : seuls les composants concernés effectuent un nouveau rendu

---

## 🎓 Leçons retenues

> **🔑 Points clés à retenir :**

1. **Mises à jour fonctionnelles de l'état** : toujours utiliser cette forme pour les timers, callbacks asynchrones et écouteurs d'événements afin d'éviter les closures obsolètes

2. **Tableaux de dépendances précis** : maintenir des dépendances exactes pour `useEffect`/`useMemo` afin de prévenir les valeurs obsolètes

3. **Clés stables** : privilégier les `id` plutôt que des indices, surtout lors du filtrage ou du réordonnancement de listes

4. **DevTools pratiques** : modifier l'état pour des expérimentations rapides ; utiliser le remontage si l'état doit être réinitialisé à partir de props modifiées

---

## 📖 Annexe – Guide rapide des DevTools

- **Modification en direct de l'état** : Components → Hooks → double-clic sur la valeur → Entrée
- **Remontage** : en-tête de l'onglet Components → icône circulaire
- **Navigation vers le code source** : panneau de droite → lien **source**
- **Mise en évidence des mises à jour** : onglet Components → icône d'engrenage → activer "Highlight updates"
- **Profilage** : onglet Profiler → Démarrer → interagir → Arrêter → analyser
