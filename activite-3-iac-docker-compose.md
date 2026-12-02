# Activité 3 — Décrire et rejouer une infrastructure applicative avec Docker Compose

**BTS SIO2 — Bloc 1 : Support et mise à disposition de services informatiques**  
**Durée : 1h**  
**Modalité : activité Docker sur Windows ou Linux**

## Compétences visées du bloc 1

Cette activité mobilise principalement les compétences suivantes du bloc 1 du BTS SIO : **mettre à disposition des utilisateurs un service informatique**, **développer la présence en ligne de l’organisation**, **répondre aux incidents et aux demandes d’assistance et d’évolution**, **gérer le patrimoine informatique**, **travailler en mode projet** et **organiser son développement professionnel**.

## Finalité

Cette troisième activité constitue l’aboutissement de la séquence. Après avoir appris à déployer localement un conteneur, sur une VM mutualisée, puis à le publier sur Render, vous devez maintenant **décrire l’infrastructure applicative dans des fichiers versionnés** afin de pouvoir la recréer de manière fiable et reproductible.

L’activité relève d’une **initiation à l’Infrastructure as Code appliquée aux conteneurs** : vous ne configurerez plus seulement un conteneur, mais vous définissez l’état attendu d’un ensemble de services, réseaux et paramètres. L’IaC consiste à provisionner et gérer l’infrastructure au moyen de code ou de fichiers de configuration plutôt que par des manipulations manuelles.

Les déploiements manuels sont jugés trop fragiles : chaque service doit désormais pouvoir être reconstruit rapidement à partir à partir du dossier du projet sur une nouvelle machine Docker.

La règle est la suivante : **si une VM tombe en panne, le service doit pouvoir être recréé à l’identique à partir des fichiers du projet et d’une commande unique**. Cette exigence traduit directement une logique d’automatisation, de reproductibilité et de qualité de service.

**Cette activité 3 peut être réalisée en local (sur votre machine) ou dans la VM mutualisée.**

---

## Objectifs pédagogiques

À l’issue de l’activité, vous serez capable de :

- décrire plusieurs services dans un `compose.yaml` ;
- structurer les communications entre services avec des réseaux Docker ;
- utiliser un reverse proxy pour exposer proprement un service ;
- externaliser certains paramètres dans un fichier `.env` ;
- détruire puis recréer l’environnement à l’identique ;
- comprendre en quoi cette démarche se rapproche de l’IaC.

---

## Prérequis techniques

- Activités 1 et 2 validées.
- Docker Engine et Docker Compose disponibles.
- Le dossier du projet de l'activité 2 (Dockerfile et dossier portfolio/).
- Docker en local ou la VM mutualisée.

Docker Compose est présenté par Docker comme un outil permettant de définir et exécuter des applications multi-conteneurs dans un fichier YAML unique. Cette spécification permet notamment de déclarer services, réseaux et volumes.

---

## Architecture cible

L’infrastructure applicative attendue est la suivante :

```text
Navigateur
   |
   v
Proxy Nginx
   |
   v
Portfolio Apache
```

Dans cette activité, nous faisons évoluer volontairement l’architecture du portfolio pour apprendre à décrire une infrastructure composée de plusieurs services. Un reverse proxy Nginx devient le point d’entrée HTTP ; le serveur Apache qui héberge le portfolio reste accessible par le réseau Docker privé, sans publication directe de son port sur la VM. L’objectif est de pouvoir recréer automatiquement l’ensemble : services, réseaux et configuration du proxy.

---

## Arborescence attendue

```text
portfolio-iac/
├── compose.yaml
├── .env
├── Dockerfile
├── README.md
├── portfolio/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── ressources/
└── nginx/
    └── default.conf
```

---

## Partie 1 — Décrire les services et leurs communications

**Durée indicative : 15 minutes**

Dans l’activité 2, votre fichier `compose.yaml` décrivait un seul service : le serveur Apache hébergeant votre portfolio. Vous allez maintenant faire évoluer ce fichier pour décrire l’architecture suivante :

```text
Navigateur du visiteur
         |
         | HTTP : port publié sur la VM
         v
    Proxy Nginx
         |
         | HTTP : port 80, réseau privé Docker
         v
  Portfolio Apache
```

Le serveur Apache ne doit plus être directement accessible par un port publié sur la VM. Seul le proxy Nginx reçoit les requêtes des visiteurs et les transmet au portfolio.

### 1. Analyser l’architecture attendue

Avant d’écrire le fichier Compose, répondez aux questions suivantes :

1. Combien de services devez-vous déclarer ? Donnez leur nom et leur rôle.
2. Quel service doit être construit à partir du `Dockerfile` déjà réalisé ?
3. Quel service utilisera directement l’image `nginx:alpine` ?
4. Quel service doit publier un port sur la VM pour recevoir les requêtes du navigateur ?
5. Dans le fichier de l’activité 2, le service `portfolio` possédait une section `ports`. Pourquoi faut-il maintenant la supprimer ?
6. Quels services doivent partager un réseau pour que Nginx puisse transmettre les requêtes à Apache ?

<details>
<summary>Voir la correction</summary>

1. **Deux services** doivent être déclarés :
   - `portfolio` : le serveur Apache qui héberge le site.
   - `proxy` : le reverse proxy Nginx, seul point d'entrée HTTP.

2. Le service **`portfolio`** : il est construit avec `build:` à partir du Dockerfile de l'activité 1.

3. Le service **`proxy`** : il utilise directement l'image `nginx:alpine`.

4. Le service **`proxy`**, avec `ports: "${HTTP_PORT}:80"`.

5. Si `portfolio` gardait sa section `ports`, Apache resterait accessible directement et contournerait le proxy. Seul Nginx doit recevoir les requêtes des visiteurs.

6. **`proxy` et `portfolio`** partagent le réseau `private`. Nginx joint Apache avec `http://portfolio:80`.

</details>

### 2. Préparer le projet

Créez un dossier `portfolio-iac` en reprenant les éléments utiles du projet précédent :

- le `Dockerfile` ;
- le dossier `portfolio/` et son contenu ;
- le fichier `README.md`.

Créez également le dossier `nginx/`. Son fichier de configuration sera rédigé dans la partie 3.

### 3. Compléter le fichier Compose

Créez un fichier `compose.yaml` à la racine du projet, puis complétez le modèle suivant. Remplacez chaque `À_COMPLÉTER` par la valeur adaptée.

```yaml
name: ${PROJECT_NAME}
services:
  portfolio:
    build: À_COMPLÉTER
    container_name: ${PROJECT_NAME}-portfolio
    restart: unless-stopped
    networks:
      - À_COMPLÉTER

  proxy:
    image: À_COMPLÉTER
    container_name: ${PROJECT_NAME}-proxy
    restart: unless-stopped
    ports:
      - "${HTTP_PORT}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - À_COMPLÉTER
    networks:
      - public
      - private

networks:
  public:
  private:
    internal: true
```

Pour vous guider :

- `build` indique le dossier contenant le `Dockerfile` ;
- le service `portfolio` doit uniquement rejoindre le réseau `private` ;
- le service `proxy` utilise l’image `nginx:alpine` ;
- `depends_on` doit désigner le service vers lequel le proxy transmettra les requêtes.

Les paramètres `${PROJECT_NAME}` et `${HTTP_PORT}` seront définis dans la partie 2. Conservez-les tels quels pour le moment.

La ligne de la section `volumes` est fournie : elle rendra le fichier de configuration Nginx du projet accessible dans le conteneur. Vous l’exploiterez dans la partie 3.

### 4. Expliquer vos choix

Dans votre `README.md`, ajoutez une rubrique « Architecture du déploiement » et répondez aux questions suivantes :

1. Dans `"${HTTP_PORT}:80"`, à quoi correspondent la valeur située à gauche et celle située à droite des deux-points ?
2. Pourquoi le service `proxy` appartient-il aux deux réseaux, alors que le service `portfolio` appartient uniquement au réseau `private` ?
3. Quelle ligne du fichier indique que le réseau `private` doit être isolé des réseaux externes ?
4. Un étudiant propose de remettre la section suivante dans le service `portfolio` :

   ```yaml
   ports:
     - "8105:80"
   ```

   Pourquoi cette modification ne respecte-t-elle plus l’architecture demandée ?

<details>
<summary>Voir la correction</summary>

1. Dans `"${HTTP_PORT}:80"`, la valeur de **gauche** (`${HTTP_PORT}`, par exemple 8105) est le port publié sur la **VM hôte** : c'est celui que le navigateur utilise. La valeur de **droite** (`80`) est le port d'écoute **dans le conteneur** Nginx. Docker redirige donc le trafic reçu sur le port de la VM vers le port 80 du conteneur.

2. Le service `proxy` doit être joignable depuis l'extérieur et joindre Apache. Il appartient donc au réseau `public`, pour recevoir les requêtes des visiteurs, et au réseau `private`, pour les transmettre à `portfolio`. Le service `portfolio` n'a aucune raison d'être exposé : il reste uniquement sur `private`, et seul le proxy peut le contacter.

3. La ligne `internal: true`, déclarée dans le réseau `private`, l'isole des réseaux externes. Les conteneurs de ce réseau ne peuvent ni être joints depuis l'extérieur, ni sortir vers Internet.

4. Avec `ports: - "8105:80"`, Apache serait publié directement sur la VM et accessible sans passer par Nginx. Le proxy serait contourné, donc le point d'entrée unique, la centralisation de la configuration HTTP et l'isolement du service disparaîtraient. L'architecture demande que seul le service `proxy` publie un port.

</details>

### Résultat attendu

À la fin de cette partie, vous devez disposer :

- d’un fichier `compose.yaml` complété, sans aucun `À_COMPLÉTER` ;
- d’une architecture dans laquelle seul le proxy publie un port sur la VM.

Ne lancez pas encore le déploiement : vous devez d’abord définir les paramètres dans la partie 2 et créer la configuration Nginx dans la partie 3.

---

## Partie 2 — Externaliser les paramètres

**Durée indicative : 5 minutes**

Créez un fichier `.env` :

```dotenv
PROJECT_NAME=portfolio-prenom-nom
HTTP_PORT=8105   # remplacer par votre port de l'annexe de l'activité 2
```

L’objectif est d’éviter de modifier le fichier `compose.yaml` à chaque changement d’étudiant ou de port. Cette pratique améliore la réutilisabilité et la lisibilité du projet.

---

## Partie 3 — Configurer le proxy Nginx

**Durée indicative : 15 minutes**

Le proxy Nginx doit recevoir les requêtes HTTP des visiteurs et les transmettre au serveur Apache qui héberge le portfolio.

### 1. Compléter la configuration

Créez le fichier `nginx/default.conf` à partir du modèle suivant :

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://À_COMPLÉTER:À_COMPLÉTER;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

La directive `proxy_pass` indique la destination vers laquelle Nginx doit transmettre les requêtes. Complétez-la en vous appuyant sur votre `compose.yaml` et sur le `Dockerfile` du portfolio.

Pour vous guider, répondez aux questions suivantes :

1. Quel est le nom du service qui héberge le portfolio dans votre fichier `compose.yaml` ?
2. Sur quel réseau Docker ce service et le proxy peuvent-ils communiquer ?
3. Sur quel port le serveur Apache écoute-t-il à l’intérieur de son conteneur ?
4. Pour joindre Apache, Nginx doit-il utiliser ce port interne ou le port `${HTTP_PORT}` publié sur la VM ?
5. Déduisez-en la ligne `proxy_pass` complète, sans oublier le point-virgule final.

<details>
<summary>Voir la correction</summary>

1. Le service qui héberge le portfolio s'appelle **`portfolio`**. C'est le nom déclaré sous `services:` dans le `compose.yaml`, et c'est lui que Nginx utilise comme nom d'hôte.

2. Ils communiquent sur le réseau **`private`**. Le service `portfolio` n'appartient qu'à ce réseau, et le service `proxy` appartient à `public` et à `private`.

3. Apache écoute sur le port **80** à l'intérieur de son conteneur (port par défaut de l'image `httpd`, documenté par `EXPOSE 80` dans le `Dockerfile`).

4. Nginx doit utiliser le **port interne (80)**. Le port `${HTTP_PORT}` n'existe que sur la VM : il sert au navigateur pour atteindre le proxy. Entre conteneurs d'un même réseau Docker, la communication se fait directement sur le port d'écoute du service.

5. La ligne complète est :

   ```nginx
   proxy_pass http://portfolio:80;
   ```

</details>

### Résultat attendu

À la fin de cette partie :

- le fichier `nginx/default.conf` doit être enregistré dans votre projet ;
- la directive `proxy_pass` doit contenir la destination du service Apache, sans aucun `À_COMPLÉTER` ;
- votre `README.md` doit contenir les réponses aux questions.

Vous pouvez maintenant passer à la partie 4 pour déployer et tester l’ensemble.

---

## Partie 4 — Déployer, détruire et recréer

**Durée indicative : 15 minutes**

> **Avant de commencer (VM mutualisée) :** arrêtez le conteneur de l'activité 2, qui utilise le même port. Dans le dossier de l'activité 2 : `docker compose down`.

Appliquez l’infrastructure déclarée :

```bash
sudo docker compose up -d --build
```

Vérifiez :

```bash
sudo docker compose ps
sudo docker compose logs --tail=50
curl -I http://localhost:8105 # remplacer par votre port
```

Détruisez ensuite l’environnement :

```bash
sudo docker compose down
```

> **Remarque :** dans le dossier d'un étudiant, `docker compose down` supprime, pour ce seul projet :
>
> - les conteneurs des services du `compose.yaml` ;
> - les réseaux créés par ce projet.
>
> Elle ne supprime ni les images, ni les volumes (sauf avec `-v`), ni les conteneurs des autres projets.

Puis recréez-le :

```bash
sudo docker compose up -d --build
```

La capacité à reconstruire l’environnement à l’identique à partir des fichiers du projet constitue la preuve principale de l’approche IaC visée dans cette activité.

---

## Partie 5 — Préparer l’attendu final de la séquence

**Durée indicative : 10 minutes**

À l’issue des trois activités, l’attendu final de la séquence est le suivant :

1. un portfolio fonctionnel ;
2. un `Dockerfile` correct ;
3. un `compose.yaml` décrivant l’infrastructure applicative ;
4. une capacité à déployer localement et sur VM mutualisée ;
5. une documentation permettant de rejouer le déploiement.

Vous ne devez donc pas seulement “faire fonctionner” un service : vous devez le rendre **reproductible et maintenable**.

---

## Livrables

Vous devez remettre :

1. le dossier complet du projet (archive nom_prenom.zip) ;
2. le `Dockerfile` ;
3. le `compose.yaml` ;
4. le fichier `.env` ;
5. la configuration Nginx ;
6. le `README.md` expliquant la reconstruction du service.

---

## Pour aller plus loin

Cette activité prépare naturellement une suite plus avancée :

- **Docker Compose** pour l’infrastructure applicative ;
- **OpenTofu/Terraform** pour provisionner l’infrastructure cloud ;
- **Ansible** pour configurer automatiquement les hôtes.

La progression complète devient alors cohérente : **conteneur local**, **déploiement mutualisé**, puis **infrastructure applicative reproductible décrite comme du code**.
