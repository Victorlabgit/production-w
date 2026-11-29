# production-w.com

Site one-page de Production W : showreel plein écran + demande de devis.

- Hébergement : GitHub Pages (branche `main`, racine), domaine dans `CNAME`.
- Vidéo : `media/showreel-1080.mp4` (ordinateur) et `media/showreel-720.mp4` (mobile), H.264, faststart.
- Formulaire : Formspree (`ENDPOINT` dans `index.html`), envoi vers contact@production-w.com.
- Mesure d'audience : `assets/consent-ga.js` (copie de toolsommelier), GA4 chargé seulement après « Accepter ».
  Événements : `cta_click` (bouton devis), `generate_lead` (formulaire envoyé), `video_unmute`, `video_fullscreen`, `social_click`.
