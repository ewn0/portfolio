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

Le portfolio est un fichier HTML unique, sans framework ni étape de build :

* **Moteur 3D (Three.js r160, modules ES) :**
  * Un **cœur de cloud organique** en morphing constant (bruit Simplex en GLSL), avec halo et liseré iridescent.
  * Un **champ de particules** de télémétrie qui réagit au curseur et aux **ondes de scan** (déclenchées au changement de section, au clic, et périodiquement).
  * **Flux de données** : arcs nœud → cœur parcourus par des paquets calculés dans le shader, accélérés sur l'expérience active.
  * **Plaques de durcissement**, **anneaux de supervision**, coques filaires, marqueurs d'expérience avec anneau de verrouillage, grille d'horizon.
  * **Post-processing** : bloom, aberration chromatique, vignette et grain.
* **Navigation :**
  * Une section par écran avec **scroll snapping** ; caméra sur une courbe Catmull-Rom, cadrage décalé pour laisser la place au texte.
  * **Indicateur de scroll** explicite sur l'accueil, bouton « Suivant » sur chaque section, navigation latérale cliquable, compteur de section.
  * Textes « décryptés » à l'apparition, journal SOC en direct et statut stable → anomalie → remédiation dans le HUD.
* **Performances & accessibilité :**
  * Plus de React / Babel au runtime (≈ 3 Mo économisés) : JavaScript natif.
  * Qualité adaptative (résolution réduite si le framerate chute), particules allégées sur mobile.
  * Respect de `prefers-reduced-motion` ; le contenu reste utilisable si WebGL est indisponible.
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
