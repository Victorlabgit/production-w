# Reprise — production-w.com

## Objectif
Site perso de production audiovisuelle de Victor Wagner (Production W) : une page, le showreel en plein écran, une seule action « Demander un devis ». 100 % gratuit.

## État actuel (30/11/2026)
- **En ligne** : https://production-w.com (GitHub Pages, branche `main`, racine). HTTPS forcé, www → apex. Tout vérifié dans le navigateur.
- **Vidéo** : `media/showreel-1080.mp4` (23,9 Mo) et `showreel-720.mp4` (15 Mo, choisie si min(écran) < 900 px), H.264 faststart, SSIM 0,991. Posters `media/poster*.jpg`. Source : `C:\Users\victo\Downloads\Showreel_Production_W.mp4`.
- **Formulaire** : Formspree, formulaire « Devis production-w.com », endpoint `https://formspree.io/f/mkjraayg` → contact@production-w.com. Test reçu dans Gmail le 29/11 à 16:32.
- **Email** : contact@production-w.com → Gmail via Forward Email (TXT chiffré, MX mx1/mx2.forwardemail.net). Vérifié.
- **Domaines (IONOS)** : production-w.com = 4 A GitHub + CNAME www → victorlabgit.github.io. production-w.fr, .info, .store = redirection HTTP IONOS vers https://production-w.com (avec www).
- **Google Analytics** : propriété GA4 « production-w.com » dans le compte « jefaismesheures.com », mesure **G-34RHNWT169** (déjà public dans le site), Paris, euro, conservation 14 mois. Chargé seulement après « Accepter » (`assets/consent-ga.js`, copie de Victorlabgit/toolsommelier). Événements : `cta_click` (bouton devis, data-ga="devis"), `generate_lead`, `video_unmute`, `video_fullscreen`, `social_click`. Tous vus dans le Temps réel.
- **Search Console** : propriété domaine `sc-domain:production-w.com` validée (TXT google-site-verification), sitemap soumis (3 pages).
- **Réseaux** : LinkedIn page 76100297 → site web, slogan et bouton d'action = https://production-w.com. Malt : aucun champ « site web » sur le profil, rien modifié. Instagram : lien modifiable seulement dans l'appli mobile.
- **QG** (Victorlabgit/mon-qg) : migrations V16 et V17 ajoutées, cache sw.js en v26.

## Décisions prises
- Typo et style : noir, « PRODUCTION W » en Helvetica gras capitales (comme le titre de la vidéo), aucune police externe.
- Favicon recréé (« W. » d'après le logo 100 × 100 de Victor). Le `logo.png` de Téléchargements est celui de ToolSommelier.
- Budgets du formulaire : Moins de 10 000 € / 10 000 à 50 000 € / Plus de 50 000 € / À définir.
- Mentions légales : EI Victor WAGNER (W.), SIRET 832 267 801 00013, adresse du siège (annuaire officiel). Hébergeur GitHub, Inc.
- HTTPS des domaines .info et .store : abandonné (« on s'en fout »).

## Règles de Victor
- Il fait le minimum : seulement mots de passe, codes, conditions, CAPTCHA et banque, regroupés en une liste courte. Le reste, Claude le fait dans le navigateur intégré.
- 100 % gratuit : jamais d'abonnement ni de carte sans prix expliqué et accord.
- Prévenir avant les actions importantes ou irréversibles.
- Jamais de chiffres inventés, jamais de données perso publiques sans accord. Le Gmail ne doit jamais apparaître sur le site.
- Claude ne saisit jamais de mot de passe, jeton ou clé.
- Répondre simplement, en français.

## Comptes utiles (aucun secret ici)
- GitHub : Victorlabgit (dépôts production-w, mon-qg, toolsommelier).
- Google : compte Google principal de Victor (son Gmail), le même pour GA4, Search Console et Gmail. Ajouter `?authuser=<son Gmail>` aux URL Google.
- IONOS : compte de Victor (un pack domaine par groupe de domaines, chacun avec un certificat SSL gratuit inclus).
- Formspree : compte au Gmail de Victor (plan gratuit, 50 envois/mois, 2 adresses liées : Gmail + contact@). Un compte orphelin créé avec une coquille dans l'adresse existe aussi, inutilisé.
- Forward Email : redirection gratuite par DNS, sans compte.

## Tâches programmées
- « Production W : generate_lead en événement clé » : 30/11 vers 10 h 07, liée à l'ancienne conversation. Rôle : dans GA4, onglet Événements récents, étoile sur `generate_lead`. Si elle ne s'exécute pas, le faire à la main.

## Reste à faire
- Claude : marquer `generate_lead` comme événement clé dans GA4 (Admin > Affichage des données > Événements > Événements récents > étoile). Vérifier si ce n'est pas déjà fait.
- Victor : IONOS, accepter les conditions du certificat SSL inclus pour production-w.fr (ssl.ionos.fr > Certificats > certificat inclus « Pas encore configuré » > production-w.fr).
- Victor : Instagram @productionw._, ajouter https://production-w.com dans l'appli mobile.

## Problèmes connus
- https://production-w.info et https://production-w.store donnent une erreur de certificat (http seulement). Accepté par Victor.
- La barre cookies masque le pied de page tant que le visiteur n'a pas choisi.
- Retirer et remettre le domaine dans GitHub Pages coupe le site environ 1 minute : à éviter.
- Le navigateur intégré met les vidéos en pause quand le panneau est masqué (normal, pas un bug du site).
