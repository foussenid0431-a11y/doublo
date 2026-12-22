# Doublo — studio de doublage vidéo, moteurs gratuits branchés

Application web en un seul fichier (`index.html`) pour doubler tes vidéos
dans une autre langue, gratuitement et sans clé API.

## Ce qui fonctionne vraiment

| Étape | Moteur gratuit | Limite à connaître |
|---|---|---|
| Transcription de la parole | Whisper (Transformers.js) dans le navigateur | Premier chargement lourd (modèle téléchargé une fois) : Wi-Fi conseillé. Ta vidéo ne part sur aucun serveur. |
| Traduction du script | MyMemory (gratuit, sans clé), relais IA gratuite Pollinations | Plafond quotidien gratuit par appareil. |
| Voix IA dans la langue choisie | TTS.ai modèle Kokoro, sans clé | Plafond quotidien ; certaines langues rares ne sont pas prises en charge par la voix gratuite (les sous-titres traduits restent possibles). |
| Script modifié par l'IA | Pollinations, sans clé | Gratuit mais limité : attente possible entre les requêtes. |
| Effacement des anciens sous-titres | Classique : flou de la zone. Pro : reconstruction de la zone | Hauteur de la zone réglable dans Réglages. |
| Sous-titres, titre incrusté, miroir, couleurs, coupes, montage anti-copie, musique de fond | Canvas + MediaRecorder dans le navigateur | Rendu en temps réel : garde l'écran ouvert pendant la génération. |
| Tes vidéos créées | Gardées sur ton appareil (IndexedDB), téléchargeables + fichier .srt | Pense à télécharger tes vidéos pour les conserver ailleurs. |
| Pré-réglages | Prêts à l'emploi + les tiens (12 maximum) | Gardés sur ton appareil. |

## Ce qui n'existe pas en gratuit fiable (Doublo ne le promet plus)

- **Clonage de la voix d'origine** ou de ta voix : à la place, voix IA gratuite,
  son d'origine gardé avec sous-titres traduits, ou ta voix enregistrée posée sur la vidéo.
- **Téléchargement direct TikTok/Instagram** depuis un site gratuit : un lien sert à
  vérifier le titre de la vidéo, puis tu importes le fichier.
- **Voix ElevenLabs** : elles demandent un compte et une clé ; Doublo gratuit ne les utilise pas.
- **Plusieurs voix distinctes** (mode Pro) : la même voix IA est utilisée pour tout le monde.

## Mettre en ligne gratuitement avec GitHub Pages

Le dépôt `doublo` existe déjà sur le compte de Diack. Pour publier :

1. Mets les fichiers de ce dossier à la racine du dépôt
   (`index.html`, `manifest.webmanifest`, `icon.svg`, `README.md`, dossier `.github`).
2. Dans le dépôt : **Settings → Pages → Build and deployment → Source : GitHub Actions**.
3. À chaque envoi sur `main`, le workflow `.github/workflows/pages.yml` publie le site.

## Sécurité

- Aucune clé API dans ce dépôt. Tes vidéos restent sur ton appareil pour la
  transcription et le montage ; seuls le texte à traduire et le script à vocaliser
  partent vers les services gratuits.
- Ne double que tes propres vidéos, ou celles pour lesquelles tu as les droits.
