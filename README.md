# 🛡️ Portfolio Interactif — Ewan Le Neillon

Bienvenue sur le dépôt de mon portfolio professionnel en cybersécurité et sécurité cloud. Ce site présente mon parcours, mes compétences et mes expériences dans le domaine des opérations de sécurité (SecOps) et du durcissement d'infrastructures.

> [!NOTE]  
> Le site est conçu comme une interface interactive inspirée d'un tableau de bord de supervision SOC (Security Operations Center), représentant un cloud vivant sous surveillance continue.

---

## 🚀 Aperçu du Profil

* **Étudiant :** Master 1 Cybersécurité — École IT Valenciennes
* **Spécialité :** Cloud Security & SecOps (durcissement, détection, remédiation)
* **Alternance :** À partir de septembre 2026 chez **Atos / Eviden** (Lille) en Cloud Security (parcours Google Cloud Partner).

---

## 🛠️ Architecture Technique & Fonctionnalités

Le portfolio est un fichier HTML unique, sans framework ni étape de build. Le style est volontairement sobre (fond papier, typographie éditoriale) ; la technique est concentrée dans un seul objet 3D.

* **Objet en verre (Three.js r169) :**
  * `MeshPhysicalMaterial` en transmission : réfraction réelle, **dispersion chromatique** et légère iridescence, éclairé par un environnement studio procédural (aucune image HDR à charger).
  * Déformation continue par bruit Simplex **dans le vertex shader** (injection `onBeforeCompile`), avec normales recalculées par différences finies : aucune géométrie recalculée côté CPU.
  * Chaque section a sa « pose » (position, échelle, forme, torsion), interpolée au scroll. Le verre réagit au curseur et vibre au clic.
  * Derrière l'objet, le numéro de section et une grille millimétrée sont tordus par la réfraction.
* **Navigation :**
  * Une section par écran avec **scroll snapping**, menu en haut, compteur et barre de progression.
  * Indicateur « Faites défiler » sur l'accueil, puis bouton « Suivant — … » sur chaque section.
  * Titres révélés ligne par ligne au changement de section.
* **Performances & accessibilité :**
  * JavaScript natif, aucune dépendance hormis Three.js (CDN).
  * Qualité adaptative (résolution réduite si le framerate chute), géométrie et dispersion allégées sur mobile.
  * Respect de `prefers-reduced-motion` ; grille CSS de repli si WebGL est indisponible.
* **Formulaire de contact** connecté à l'API **Web3Forms** (clé d'accès publique).

---

## 📂 Structure du Projet

```
portfolio/
├── index.html       # Page complète : HTML, CSS, UI et scène Three.js
├── README.md        # Présentation et documentation du projet
├── LICENSE          # Licence d'utilisation MIT
└── .gitignore       # Fichiers exclus du versionnement
```

---

## ⚙️ Comment lancer le projet en local ?

### 1. Cloner le dépôt
```bash
git clone https://github.com/ewn0/portfolio.git
cd portfolio
```

### 2. Lancer un serveur local
Pour éviter les restrictions des navigateurs sur `file://`, lancez un serveur HTTP local dans le dossier :

* **Avec Python (Recommandé) :**
  ```bash
  python -m http.server 8000
  ```
  Ouvrez ensuite [http://localhost:8000](http://localhost:8000) dans votre navigateur.

* **Avec Node.js (via npx) :**
  ```bash
  npx serve
  ```

* **Avec VS Code :**
  Utilisez l'extension **Live Server** et cliquez sur "Go Live".

---

## ⚖️ Licence

Ce projet est sous licence [MIT](LICENSE). Vous pouvez librement l'utiliser et l'adapter pour votre propre portfolio.
