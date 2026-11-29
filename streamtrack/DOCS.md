# StreamTrack

StreamTrack et sa base PostgreSQL tournent dans cet add-on. Les données sont dans le dossier de l'add-on et sont
incluses dans les sauvegardes Home Assistant (l'add-on s'arrête une minute pendant la sauvegarde).

## Installation (une fois)

1. **Clé TMDB** : crée un compte sur [themoviedb.org](https://www.themoviedb.org/signup), puis demande une clé
   dans Paramètres › API (usage personnel, non commercial). Copie le **jeton d'accès en lecture de l'API**.
2. **Accès à l'image** : l'image est privée sur GitHub. Le registre `ghcr.io` déjà ajouté pour TrailFit suffit
   (Boutique › ⋮ › Registres) ; sinon, ajoute-le avec un jeton GitHub _classic_ qui n'a que le droit
   `read:packages`.
3. **Dépôt** : dans Boutique › ⋮ › Dépôts, ajoute exactement `https://github.com/Joezzef/streamtrack-addon`
   (sans `.git` ni `/` final : le nom d'hôte interne de l'add-on en dépend).
4. Installe **StreamTrack**, remplis la configuration, démarre-le et active **Mise à jour automatique** et
   **Chien de garde**.
5. Dans le **Journal** de l'add-on, relève le mot de passe provisoire du compte, connecte-toi, puis change-le dans
   Réglages › Compte.

L'add-on ne démarre pas tant que l'adresse publique n'est pas remplie.

## Configuration

| Option               | Rôle                                                                                                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Adresse publique     | Obligatoire. L'adresse HTTPS du tunnel Cloudflare, par exemple `https://streamtrack.mondomaine.fr`.                                                                               |
| Compte               | Ton adresse e-mail. Le compte est créé au démarrage s'il n'existe pas ; un mot de passe provisoire s'affiche une fois dans le journal. Il n'y a pas d'inscription depuis le site. |
| Nouveau mot de passe | Mot de passe oublié : coche, redémarre, lis le nouveau mot de passe dans le journal, puis **décoche** (sinon il change à chaque démarrage). Les sessions ouvertes sont fermées.   |
| Clé TMDB             | Le jeton d'accès en lecture (ou l'ancienne clé d'API de 32 caractères). Sans clé, l'appli démarre mais ne peut rien charger.                                                      |

## Tunnel Cloudflare

StreamTrack n'ouvre aucun port sur le réseau de la maison : le tunnel l'atteint par le réseau interne de Home
Assistant, à l'adresse `http://f54cbc46-streamtrack:3000` (nom d'hôte également affiché sur la page de l'add-on).

- **Tunnel géré dans l'add-on Cloudflared** : ajoute dans l'option `additional_hosts`, à côté de TrailFit :

  ```yaml
  additional_hosts:
    - hostname: streamtrack.mondomaine.fr
      service: http://f54cbc46-streamtrack:3000
  ```

- **Tunnel géré depuis le tableau de bord Cloudflare** (jeton Zero Trust) : crée le nom d'hôte public dans
  Zero Trust › Networks › Tunnels, avec le service `http://f54cbc46-streamtrack:3000`.

Tant que tu es seul à utiliser StreamTrack, protège l'adresse avec Cloudflare Access.

## Mises à jour

Chaque push sur `main` du dépôt `streamtrack` publie une nouvelle version.

- **Avec le webhook (conseillé)** : la mise à jour s'installe une minute après la fin du déploiement.
- **Sans webhook** : Home Assistant voit la nouvelle version dans les 3 heures, mais n'installe une mise à jour
  automatique qu'au moins 24 heures après l'avoir vue. Une version plus récente repousse ce délai.

Home Assistant fait une sauvegarde de l'add-on avant chaque mise à jour. Si une version pose problème, restaure
cette sauvegarde. Ne supprime donc jamais d'anciennes versions de l'image sur GitHub.

### Webhook

Crée cette automatisation (la même que celle de TrailFit, avec un autre identifiant et l'entité de StreamTrack,
à vérifier dans Paramètres › Entités) :

```yaml
alias: StreamTrack — installer la nouvelle version
triggers:
  - trigger: webhook
    webhook_id: streamtrack-deploy-REMPLACER-PAR-UNE-CHAINE-ALEATOIRE
    allowed_methods: [POST]
    local_only: false
actions:
  - action: homeassistant.update_entity
    target:
      entity_id: update.streamtrack_update
  - wait_template: "{{ state_attr('update.streamtrack_update', 'latest_version') == trigger.json.version }}"
    timeout: '00:05:00'
    continue_on_timeout: false
  - action: update.install
    target:
      entity_id: update.streamtrack_update
    data:
      backup: true
```

Puis, dans le dépôt GitHub `streamtrack`, ajoute le secret `HA_WEBHOOK_URL` :
`https://<adresse publique de Home Assistant>/api/webhook/<identifiant du webhook>`.

## Sécurité

Home Assistant installe les mises à jour sans redemander d'accord. Ce qui tourne sur le Pi dépend donc de ton
compte GitHub : double authentification, et branche `main` du dépôt `streamtrack` protégée.

Les données de films, de séries et de plateformes viennent de [TMDB](https://www.themoviedb.org/) et de
[JustWatch](https://www.justwatch.com/). This product uses the TMDB API but is not endorsed or certified by TMDB.
