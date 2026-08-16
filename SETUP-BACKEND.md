# VYMORI — brancher le vrai backend

## Choix
La première fondation backend est Supabase : Auth + Postgres + Storage + RLS.
La clé navigateur doit être une publishable key. **Ne jamais mettre `service_role` dans le PWA.**

## 1. Créer le projet
Créer un projet Supabase, puis ouvrir SQL Editor.

## 2. Base de données
Copier tout `backend/supabase/schema.sql` dans SQL Editor et exécuter.

Le schéma crée :
- profils publics
- comptes/authentification
- posts
- abonnements
- likes
- commentaires
- réputation et historique de notation
- notifications
- conversations/messages
- stockage avatars
- table configurable de majorité par pays

## 3. Config navigateur
Copier `backend/config.example.js` vers `backend/config.js`, puis mettre l'URL du projet et la publishable key.

Ne jamais publier une clé `service_role`.

## 4. Charger le backend dans le PWA
Ajouter avant le script principal de `index.html` :

```html
<script src="backend/config.js"></script>
<script type="module" src="backend/vymori-backend.js"></script>
```

## 5. Auth
Le backend utilise `signUp()` et `signInWithPassword()` de Supabase Auth.
L'email confirmation doit rester activée en production.

## 6. Sécurité
RLS est activé sur les tables applicatives. Les règles déterminent qui peut lire/modifier chaque ligne.

## 7. Réputation
La note est écrite via la fonction SQL `submit_rating()` afin que le score ne soit jamais calculé ou falsifié par le navigateur.
Une seule note active par couple notateur/cible existe, mais elle peut être modifiée.

## 8. Important
Sans les identifiants Supabase du propriétaire du projet, ce package ne peut pas créer un backend distant à sa place. Le code et le schéma sont prêts ; la connexion réelle nécessite la création/configuration du projet.
