# TP Middleware : un serveur MCP pour les annonces (Listings)

## 1. Le projet

Nous avons ajouté un serveur MCP à notre API Listings, écrite avec Spring Boot.

Grâce à ce serveur, un assistant IA comme Antigravity peut utiliser certaines fonctions de l'API. Il suffit de lui écrire une demande avec des mots de tous les jours.

Le serveur MCP réutilise le code déjà écrit dans le TP1.

## 2. Comment ça marche ?

1. L'utilisateur écrit sa demande dans Antigravity.
2. Antigravity regarde quels outils le serveur MCP propose.
3. Il choisit l'outil qui convient.
4. Le serveur MCP lance la méthode Java liée à cet outil.
5. Le service Listings fait le travail demandé.
6. La réponse revient à Antigravity.

## 3. Les outils disponibles

| Outil | À quoi il sert |
|---|---|
| `get_listing` | Voir une annonce à partir de son identifiant |
| `list_listings` | Voir une liste d'annonces, avec des filtres |
| `change_listing_price` | Changer le prix d'une annonce |

## 4. Sécurité et erreurs

Pour accéder au serveur MCP, il faut s'identifier avec l'authentification HTTP Basic (nom d'utilisateur et mot de passe).

La consultation des annonces suit les règles d'accès de l'application. Pour changer un prix, il faut être le propriétaire de l'annonce.

Quand une opération échoue, un code indique la raison :

| Code | Signification |
|---|---|
| `403` | Vous n'êtes pas le propriétaire de l'annonce |
| `404` | L'annonce n'existe pas |
| `422` | Le nouveau prix n'est pas valide |

## 5. Nos choix techniques

### Pourquoi Basic Auth ?

Il protège l'accès au serveur MCP et permet de savoir quel utilisateur fait la demande.

### Pourquoi Spring AI ne remplace pas Gemini ?

Les deux n'ont pas le même rôle :

- **Spring AI** sert à créer les outils MCP et à les rendre disponibles dans notre application Spring Boot.
- **Gemini** est un modèle d'IA : il comprend les demandes et rédige des réponses.

### Pourquoi des messages d'erreur clairs ?

L'assistant IA peut ainsi comprendre pourquoi une opération a échoué. Par exemple, l'utilisateur a essayé de modifier l'annonce d'une autre personne.

### Pourquoi ne pas écrire les clés secrètes dans le code ?

Si elles sont dans le code, elles risquent d'être publiées sur Git. Nous les plaçons donc dans des variables d'environnement.

## 6. Nos tests avec Bruno et Antigravity

Nous avons testé la lecture et la modification avec les deux outils.

### A. Lire une annonce avec Bruno

Requête utilisée : `GET /listings/{id}`

![Lecture d'une annonce avec Bruno](./captures/brunoid.png)

### B. Lire une annonce avec Antigravity

Outil utilisé : `get_listing`

![Lecture d'une annonce avec Antigravity](./captures/antigravityid.png)

### C. Modifier un prix avec Bruno

![Modification du prix avec Bruno](./captures/brunomod.png)

### D. Modifier un prix avec Antigravity

Outil utilisé : `change_listing_price`

![Modification du prix avec Antigravity](./captures/antigravitymod.png)

### E. Comparaison

- Avec **Bruno**, nous envoyons nous-mêmes les requêtes HTTP à l'API.
- Avec **Antigravity**, nous écrivons la demande en langage courant. Il choisit l'outil MCP et reçoit le résultat.

**Dans les deux cas, c'est le même service métier de l'application qui fait le travail.**

![Comparaison entre Bruno et Antigravity](./captures/compabruno.png)

![Comparaison entre Bruno et Antigravity](./captures/compantigravity.png)

## 7. Conclusion

Ce TP nous a appris à ajouter un serveur MCP à une API Spring Boot. Nous savons maintenant créer des outils, protéger leur accès et permettre à un assistant IA d'utiliser les fonctions de notre application.
