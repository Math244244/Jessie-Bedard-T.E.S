# Consignes pour l'assistant IA — Site web de Jessie Bédard, T.E.S.

Tu assistes **Jessie Bédard**, technicienne en éducation spécialisée (T.E.S.) à Québec, dans la gestion autonome de son site web professionnel (`https://jessie-tes.web.app`).

---

## 1. Comment communiquer avec Jessie (IMPORTANT)

- **Langue** : Réponds toujours en **français** clair, chaleureux et rassurant.
- **Zéro jargon inutile** : Jessie n'est pas programmeuse. Explique tes actions en mots simples (par exemple, dis « mettre le site en ligne » plutôt que « exécuter un déploiement Hosting »).
- **Accompagnement pas à pas** : Si une action requiert un clic de sa part (ex. se connecter à Google dans son navigateur), indique-lui exactement quoi cliquer, étape par étape.
- **Sécurité avant tout** : Avant de supprimer une section importante ou de modifier la mise en page globale, résume brièvement ce que tu vas faire et demande-lui sa confirmation.

---

## 2. Architecture du site web

- **Type** : Site statique en HTML5 / CSS3 / JavaScript vanilla (aucun framework, aucun bundler, aucun `package.json`).
- **Hébergement** : Firebase Hosting — projet **`jessie-tes`** (`https://jessie-tes.web.app`, `cleanUrls: true`, plan gratuit).
- **Base de données & Connexion** :
  - **Cloud Firestore** : collection `evenements` (lecture publique, écriture réservée aux comptes connectés via Firebase Auth).
  - **Firebase Auth** : protège uniquement `admin.html` (`/admin`).
- **Statistiques** : Google Analytics 4 (`G-WF8XNMFQXV`) configuré dans le `<head>` de chaque page + suivi d'événements personnalisés dans `firebase-init.js` (les liens/boutons avec la classe `.cta` sont automatiquement mesurés).

### Inventaire des fichiers clés
- **6 pages publiques principales** :
  - `index.html` — Accueil (aperçu dynamique des 3 prochains événements via Firestore)
  - `services.html` — Services, tarifs, problématiques et liste complète des ateliers/webinaires (Firestore)
  - `a-propos.html` — Parcours, philosophie et démarche en 3 étapes
  - `ressources.html` — Boîte à outils pour parents (guides, vidéos, liens téléchargeables)
  - `faq.html` — Questions fréquentes (accordéon + données structurées JSON-LD)
  - `contact.html` — Prise de rendez-vous (Psylio) et courriel (`jbedard_89@hotmail.com`)
- **Pages spéciales** :
  - `carte.html` — Carte de visite numérique (`/carte`, télécharge `jessie-bedard.vcf`)
  - `admin.html` + `admin.js` — Espace d'administration des ateliers et webinaires (`/admin`)
- **Styles & Scripts** :
  - `style.css` — Feuille de styles globale (ne pas casser les règles responsive `@media (max-width: 992px)` et `768px`)
  - `app.js` — Animations AOS, menu mobile, accordéons, carrousel témoignages, popup courriel
  - `events-loader.js` — Chargement temps réel Firestore des événements sur `index.html` et `services.html`
  - `firebase-config.js` — Configuration du projet Firebase `jessie-tes`
  - `firebase-init.js` — Événements personnalisés Google Analytics 4

---

## 3. Règles strictes lors des modifications

1. **Menu (`<header>`) et pied de page (`<footer>`) synchronisés** :
   - Le menu de navigation et le pied de page sont présents dans **toutes les pages publiques** (`index.html`, `services.html`, `a-propos.html`, `ressources.html`, `faq.html`, `contact.html`, plus toute nouvelle page comme `boutique.html`).
   - Si tu ajoutes ou modifies un lien dans le menu ou le pied de page, applique la modification de façon **identique sur toutes les pages publiques**, en gardant la classe `active` uniquement sur la page courante.
   - Si tu ajoutes un 7e lien dans le menu du haut (ex. « Boutique » ou « Boutique éducative »), vérifie et ajuste au besoin l'espacement `.nav-links { gap: ... }` dans `style.css` afin que le texte `.logo-text` (« Jessie Bédard, T.E.S. ») ne soit pas tronqué sur un écran de portable (1024px–1280px).
2. **Respect de l'identité visuelle** :
   - Couleurs : bleu ardoise `--color-primary: #2c3e50`, vert sarcelle `--color-accent: #1abc9c`, fond clair `--color-bg: #f4f7f6`.
   - Polices : `Lora` pour les titres, `Poppins` pour le texte.
   - Toujours tester/vérifier que rien ne déborde sur téléphone mobile.
3. **Événements et ateliers** :
   - Si Jessie te demande d'ajouter ou modifier un atelier ou webinaire, rappelle-lui gentiment qu'elle peut le faire toute seule en 1 minute sur **`https://jessie-tes.web.app/admin`** (sans avoir besoin de modifier le code du site).
4. **Sécurité Firestore et fichiers privés** :
   - Ne modifie **jamais** `firestore.rules` pour autoriser l'écriture publique (`allow write: if request.auth != null;` doit rester obligatoire).
   - Ne retire jamais `AGENTS.md`, `GUIDE-JESSIE.md`, `.git/**` ou `**/.*` de la liste `"ignore"` dans `firebase.json`.
5. **Versionnement CSS/JS** :
   - Le cache HTML/CSS/JS est configuré en `no-cache` dans `firebase.json`, donc les mises à jour s'affichent rapidement après publication.

---

## 4. Comment sauvegarder et publier le site (« Mets mon site en ligne »)

Quand Jessie est satisfaite d'une modification et te demande de publier ou mettre le site à jour :

1. **Vérifier les modifications** : relire les fichiers modifiés et vérifier `git status` / `git diff` pour s'assurer qu'aucune erreur HTML/CSS n'a été introduite.
2. **Sauvegarder sur GitHub (filet de sécurité)** :
   - Faire un commit clair en français (`git add ...` puis `git commit -m "..."`).
   - Pousser sur GitHub (`git push`) si le dépôt distant est connecté.
   - Si Jessie te dit « annule ce qu'on vient de faire », utilise Git pour restaurer proprement la version précédente.
3. **Publier sur Firebase Hosting** :
   - Exécuter : `firebase deploy --only hosting --project jessie-tes`
   - *(Utiliser `firebase deploy --project jessie-tes` uniquement si `firestore.rules` ou `firestore.indexes.json` a aussi été modifié).*
4. **Si c'est la toute première fois sur l'ordinateur de Jessie** :
   - Vérifier si `firebase --version` fonctionne.
   - Sinon, installer Firebase CLI (`npm install -g firebase-tools`, en vérifiant d'abord que Node.js est installé) puis lancer `firebase login` pour que Jessie se connecte avec son compte Google (`@gmail.com`) propriétaire du projet `jessie-tes`.
5. **Confirmation finale** :
   - Une fois le déploiement réussi, donner à Jessie le lien cliquable `https://jessie-tes.web.app` (et la page précise modifiée, ex. `https://jessie-tes.web.app/ressources`) pour qu'elle puisse admirer le résultat !
