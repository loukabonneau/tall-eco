# Tall-Eco · Site de demande de collecte de cartons

Site d'une page : le client indique le nom de son entreprise, le nombre de cartons, l'adresse de collecte et ses horaires d'ouverture. Les réponses sont enregistrées dans un **Google Sheets** (la base de données).

Fichiers :
- `index.html` — le site
- `apps-script.gs` — le petit programme qui écrit les réponses dans Google Sheets

---

## Étape 1 — Créer la base de données (Google Sheets) · 5 min

1. Va sur https://sheets.google.com et crée une feuille vide, nomme-la « Tall-Eco – Demandes ».
2. Menu **Extensions → Apps Script**.
3. Efface le code présent, colle tout le contenu de `apps-script.gs`, puis clique sur 💾 Enregistrer.
4. En haut à droite : **Déployer → Nouveau déploiement**.
   - Roue dentée « Sélectionner le type » → **Application Web**
   - Exécuter en tant que : **Moi**
   - Qui a accès : **Tout le monde**
   - Clique **Déployer**, puis **Autoriser l'accès** avec ton compte Google
     (si Google affiche « Application non validée » : *Paramètres avancés → Accéder au projet*).
5. Copie l'**URL de l'application Web** (elle finit par `/exec`).

## Étape 2 — Relier le site à la base

Ouvre `index.html`, cherche la ligne :

```js
const SCRIPT_URL="COLLE_ICI_L_URL_DU_SCRIPT";
```

et remplace le texte entre guillemets par l'URL copiée. Enregistre.

## Étape 3 — Mettre le site en ligne sur GitHub Pages · 5 min

1. Crée un compte sur https://github.com si besoin.
2. Bouton **+ → New repository**. Nom : `tall-eco`. Coche **Public**. Clique **Create repository**.
3. Clique **uploading an existing file**, glisse `index.html` (et `README.md`), puis **Commit changes**.
4. Onglet **Settings → Pages**. Source : **Deploy from a branch**, Branch : **main**, dossier **/ (root)** → **Save**.
5. Attends 1 à 2 minutes : ton site est en ligne à l'adresse
   `https://TON-PSEUDO.github.io/tall-eco/`

## Étape 4 — Tester

Ouvre le site sur ton téléphone, envoie une demande test : une ligne doit apparaître dans la feuille Google Sheets.

## Étape 5 — QR code

Envoie l'adresse du site à Claude pour obtenir le QR code définitif.

---

*Si tu modifies `apps-script.gs` plus tard : Déployer → Gérer les déploiements → ✏️ → Version : Nouvelle version, sinon l'ancienne reste active.*
