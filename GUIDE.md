# Navi Albo — Alexa + Navidrome

Skill Alexa auto-hébergée pour écouter la bibliothèque Navidrome du homelab Albo sur les Echo.

**Invocation vocale : « ma discothèque »** (le nom de la skill reste « Navi Albo » dans la console ; « Navi Albo » n'était pas reconnu par les Echo en français).

## Serveur (déjà en place)

- Domaine public : `https://immich-bald.duckdns.org/navi-alexa/` (même certificat Let's Encrypt que l'hôte Immich, aucun nouveau certificat).
- Endpoint de la skill : `https://immich-bald.duckdns.org/navi-alexa/`.
- API Subsonic pour Alexa : `https://immich-bald.duckdns.org/navi-alexa/rest/...` → Navidrome (utilisateur dédié non-admin `alexa`).
- La skill interne `AskNavidrome` v0.10 tourne sur le homelab (conteneur `asknavidrome`), patchée en français et avec transcodage MP3 à la demande.
- Aucun compte admin Navidrome n'est utilisé.

## Ce que tu dois faire (compte Amazon Developer, gratuit)

1. Va sur https://developer.amazon.com/alexa/console/ask et connecte-toi avec **le compte Amazon utilisé sur tes Echo** (crée le compte développeur gratuit si demandé).
2. Clique **Create Skill** :
   - Nom : `Navi Albo`
   - Locale principale : **Français (FR)**
   - Expérience : **Music & Audio** (ou Audio) ; modèle : **Custom**
   - Hébergement : **Provision your own**, puis **Start from Scratch** → **Create Skill**.
3. Onglet **Build** → **Interaction Model** → **JSON Editor** : efface tout et colle le contenu de
   `https://raw.githubusercontent.com/alexbdrt-coder/navidrome-alexa-albo/main/alexa-fr.json`
   puis **Save Model**.
4. Onglet **Build** → **Interfaces** → active **Audio Player** → **Save Interfaces**.
5. Onglet **Build** → **Endpoint** :
   - HTTPS
   - Default Region : `https://immich-bald.duckdns.org/navi-alexa/`
   - Type de certificat : *My development endpoint has a certificate from a trusted certificate authority*
   - **Save Endpoints**.
6. **Build** → **Build Model** (attends que ce soit terminé).
7. Copie le **Skill ID** (`amzn1.ask.skill.…`) affiché dans **Build → Endpoint** et envoie-le-moi par message (ce n'est pas un secret).
8. Dans l'onglet **Test**, active **Skill testing is enabled in: Development**. Dans l'app Alexa : **Skills → Mes skills → Dev** → active **Navi Albo** sur tes Echo.

## Commandes

- « Alexa, ouvre ma discothèque » puis « joue du hardstyle » / « joue Angerfist » / « joue l'album … de … »
- « Alexa, demande à ma discothèque de jouer du rock »
- « Alexa, pause », « Alexa, suivant », « Alexa, précédent », « Alexa, arrête »
- « Alexa, ouvre ma discothèque » puis « quelle chanson joue » / « ajoute cette chanson à mes favoris »
- « Alexa, demande à ma discothèque de jouer mes favoris » / « de jouer de la musique aléatoire »

Remarque : la voix de réponse de la skill est en français ; les noms d'artistes/albums doivent être prononcés comme dans la bibliothèque.
