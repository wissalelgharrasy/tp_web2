# Chapitre 6 — Solutions des TPs HTTP

> 5 TPs résolus · DevTools · cURL · Fetch API · Sécurité · Cache

---

## TP 01 — Exploration avec les DevTools

### Réponses aux questions

**Q1 · Code de statut**  
`200 OK` — La requête GET sur `httpbin.org/get` retourne 200 car la ressource existe et la requête est valide.

**Q2 · Headers de requête envoyés**  
Headers principaux : `Host`, `User-Agent`, `Accept`, `Accept-Language`, `Accept-Encoding`, `Connection: keep-alive`.

**Q3 · Content-Type de la réponse**  
`application/json` — httpbin renvoie toujours du JSON, le Content-Type indique au navigateur comment interpréter le corps de la réponse.

---

### Code Fetch GET & POST

```js
// GET — récupérer des données
fetch('https://httpbin.org/get')
  .then(r => r.json())
  .then(data => {
    console.log('URL:', data.url);
    console.log('Headers reçus:', data.headers);
  });

// POST — envoyer des données JSON
fetch('https://httpbin.org/post', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'John', age: 30 })
})
  .then(r => r.json())
  .then(data => console.log('Corps reçu:', data.json));
```

---

### Tableau des codes de statut

| URL                      | Méthode | Code              | Content-Type     |
|--------------------------|---------|-------------------|------------------|
| httpbin.org/get          | GET     | 200 OK            | application/json |
| httpbin.org/post         | POST    | 200 OK            | application/json |
| httpbin.org/status/201   | GET     | 201 Created       | text/html        |
| httpbin.org/status/404   | GET     | 404 Not Found     | text/html        |
| httpbin.org/status/500   | GET     | 500 Internal Error| text/html        |
| httpbin.org/redirect/3   | GET     | 302 Found         | text/html        |

> **Astuce DevTools :** Dans l'onglet Network, cochez `Preserve log` pour voir les redirections chaînées — chaque étape apparaît séparément avec son propre code de statut.

---

## TP 02 — Maîtrise de cURL

### GET simple

```bash
# Corps seulement
curl https://httpbin.org/get

# Avec headers de réponse (-i = include headers)
curl -i https://httpbin.org/get

# Mode verbose — affiche tout (requête + réponse)
curl -v https://httpbin.org/get
```

**Différence entre `-i` et `-v`**  
- `-i` : affiche les headers de réponse suivis du corps.  
- `-v` : affiche tout — négociation TLS, headers envoyés (`>`) et reçus (`<`) — mode debug complet.

---

### POST avec données

```bash
# Form data (application/x-www-form-urlencoded)
curl -X POST -d "name=John&email=john@example.com" \
  https://httpbin.org/post

# JSON — nécessite le header Content-Type
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@example.com"}' \
  https://httpbin.org/post
```

---

### Headers personnalisés

```bash
# Ajouter des headers avec -H
curl -H "Authorization: Bearer mon-token-secret" \
  -H "Accept: application/json" \
  https://httpbin.org/headers
```

---

### Redirections & téléchargement

```bash
# Sans -L : s'arrête à la 1ère redirection (302)
curl https://httpbin.org/redirect/3

# Avec -L : suit automatiquement toutes les redirections
curl -L https://httpbin.org/redirect/3

# Télécharger avec nom personnalisé (-o)
curl -o image.png https://httpbin.org/image/png

# Télécharger en gardant le nom du fichier distant (-O)
curl -O https://example.com/fichier.pdf
```

---

### ★ Exercice avancé — solution complète

```bash
# POST + JSON + header custom + afficher headers réponse
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -H "X-Custom-Header: MonHeader" \
  -d '{"action": "test", "value": 42}' \
  https://httpbin.org/post
```

---

## TP 03 — API REST avec JavaScript

### GET basique

```js
async function getUsers() {
  try {
    const response = await fetch(
      'https://jsonplaceholder.typicode.com/users'
    );
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const users = await response.json();
    console.log(users);
    return users;
  } catch (error) {
    console.error('Erreur:', error);
  }
}
```

---

### POST — créer une ressource

```js
async function createPost(data) {
  const response = await fetch(
    'https://jsonplaceholder.typicode.com/posts',
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    }
  );
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json(); // Retourne 201 Created
}

// Utilisation
createPost({
  title: 'Mon article',
  body: 'Contenu de l\'article',
  userId: 1
}).then(console.log);
```

---

### PUT et DELETE

```js
// PUT — remplace toute la ressource
async function updatePost(id, data) {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${id}`,
    {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    }
  );
  return response.json();
}

// DELETE — supprime la ressource
async function deletePost(id) {
  const response = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${id}`,
    { method: 'DELETE' }
  );
  return response.ok; // true si 200 OK
}
```

---

### ★ Exercice — fetchWithRetry

```js
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);

      // Succès ou erreur client (4xx) — ne pas réessayer
      if (response.ok || response.status < 500) return response;

      // Erreur 5xx — réessayer si tentatives restantes
      console.warn(`Tentative ${attempt}/${maxRetries} échouée: HTTP ${response.status}`);
      if (attempt === maxRetries)
        throw new Error(`Échec après ${maxRetries} tentatives`);

    } catch (err) {
      if (attempt === maxRetries) throw err;
    }

    // Attendre 1 seconde avant de réessayer
    await new Promise(resolve => setTimeout(resolve, 1000));
  }
}

// Utilisation
fetchWithRetry('https://httpbin.org/status/500', {}, 3)
  .then(r => console.log('Succès:', r.status))
  .catch(err => console.error('Abandon:', err.message));
```

---

## TP 04 — Analyse des headers de sécurité

### Vérifier les headers

```bash
# Headers de réponse (HEAD request)
curl -I https://google.com

# Filtrer les headers de sécurité importants
curl -s -I https://github.com | \
  grep -iE "strict-transport|x-frame|x-content-type|content-security|referrer-policy"
```

---

### Tableau de référence

| Header                      | Rôle                              | Valeur recommandée                       |
|-----------------------------|-----------------------------------|------------------------------------------|
| Strict-Transport-Security   | Force HTTPS pour futures requêtes | `max-age=31536000; includeSubDomains`    |
| X-Frame-Options             | Prévient le clickjacking          | `DENY`                                   |
| X-Content-Type-Options      | Empêche le MIME sniffing          | `nosniff`                                |
| Content-Security-Policy     | Définit les sources autorisées    | `default-src 'self'`                     |
| Referrer-Policy             | Contrôle les infos dans Referer   | `strict-origin-when-cross-origin`        |

---

### ★ Exercice — Analyse de 3 sites

| Site       | HSTS               | X-Frame | CSP     | Note |
|------------|--------------------|---------|---------|------|
| github.com | max-age=31536000   | DENY    | Complexe| A+   |
| google.com | max-age=10886400   | Via CSP | Présent | A    |
| Votre site | À remplir          | À remplir | À remplir | — |

> Pour noter votre site, utilisez `securityheaders.com` ou la commande cURL ci-dessus. La note va de F (aucun header) à A+.

---

## TP 05 — Cache HTTP

### Observer le cache

```bash
# Première requête — observer les headers de cache
curl -i https://httpbin.org/cache/60

# Headers à observer dans la réponse :
# Cache-Control: public, max-age=60
# ETag: "valeur-unique-de-la-ressource"
# Expires: [date + 60 secondes]
```

---

### Requêtes conditionnelles avec ETag

```bash
# Étape 1 : obtenir l'ETag de la ressource
curl -i https://httpbin.org/etag/test123
# → Réponse : ETag: "test123", status 200 OK

# Étape 2 : requête conditionnelle avec If-None-Match
curl -i -H "If-None-Match: test123" https://httpbin.org/etag/test123
# → Si ressource inchangée : 304 Not Modified (pas de corps)
# → Si ressource modifiée  : 200 OK avec nouveau contenu
```

> Le **304 Not Modified** économise de la bande passante : le serveur renvoie seulement les headers, le navigateur utilise sa copie locale.

---

### ★ Exercice — Headers Cache-Control par type de fichier

```js
const express = require('express');
const app = express();

// Images — cachées 1 an (contenu statique)
app.get('/images/*', (req, res, next) => {
  res.set('Cache-Control', 'public, max-age=31536000, immutable');
  next();
});

// CSS/JS — cachés 1 semaine avec revalidation
app.get(['/css/*', '/js/*'], (req, res, next) => {
  res.set('Cache-Control', 'public, max-age=604800, must-revalidate');
  next();
});

// HTML — jamais caché (contenu dynamique)
app.get('/*.html', (req, res, next) => {
  res.set('Cache-Control', 'no-cache, no-store, must-revalidate');
  next();
});

app.use(express.static('public'));
```

---

### Récapitulatif des directives Cache-Control

| Directive        | Signification                               |
|------------------|---------------------------------------------|
| `max-age=N`      | Valide pendant N secondes                   |
| `no-cache`       | Stocker mais revalider avant chaque usage   |
| `no-store`       | Ne jamais stocker (données sensibles)       |
| `immutable`      | Ne jamais revalider                         |
| `must-revalidate`| Revalider obligatoirement après expiration  |
| `public`         | CDN/proxy peuvent mettre en cache           |
| `private`        | Seulement le navigateur (pas CDN)           |

---

## ★ Exercices Récapitulatifs

### Exercice 1 — Client HTTP minimaliste

```html
<input id="url" placeholder="https://httpbin.org/get" />
<select id="method">
  <option>GET</option>
  <option>POST</option>
  <option>PUT</option>
  <option>DELETE</option>
</select>
<textarea id="body" placeholder='{"key": "value"}'></textarea>
<button onclick="sendRequest()">Envoyer</button>
<pre id="output"></pre>

<script>
async function sendRequest() {
  const url    = document.getElementById('url').value;
  const method = document.getElementById('method').value;
  const body   = document.getElementById('body').value;

  const options = { method };
  if (body && method !== 'GET') {
    options.headers = { 'Content-Type': 'application/json' };
    options.body = body;
  }

  const res = await fetch(url, options);
  const headers = [...res.headers]
    .map(([k, v]) => `${k}: ${v}`)
    .join('\n');
  const data = await res.text();

  document.getElementById('output').textContent =
    `STATUS: ${res.status} ${res.statusText}\n\nHEADERS:\n${headers}\n\nBODY:\n${data}`;
}
</script>
```

---

### Exercice 2 — Questions théoriques

**1 · Différence entre `no-cache` et `no-store`**  
`no-cache` : stocké en cache mais revalidé avant usage (peut retourner 304 et économiser de la bande passante).  
`no-store` : rien n'est stocké, chaque requête repart de zéro. À utiliser pour les données ultra-sensibles (bancaires, médicales).

**2 · Pourquoi POST n'est pas idempotent**  
POST crée une nouvelle ressource à chaque appel. 3 appels = 3 ressources créées. PUT et DELETE sont idempotents : le résultat est identique quel que soit le nombre d'appels.

**3 · Que se passe-t-il avec un 301**  
`301 Moved Permanently` : le navigateur redirige vers l'URL du header `Location` et mémorise cette redirection. Les futures requêtes iront directement à la nouvelle URL. Différent du 302 (temporaire, non mis en cache).

**4 · À quoi sert le header `Origin`**  
Indique l'origine (protocole + domaine + port) de la requête. Utilisé dans CORS : le serveur vérifie si cette origine est autorisée et répond avec `Access-Control-Allow-Origin`.

**5 · Pourquoi `HttpOnly` sur les cookies de session**  
Empêche JavaScript d'accéder au cookie via `document.cookie`. Protection contre XSS : même si du code malveillant est injecté, il ne peut pas voler le token de session.