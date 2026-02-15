# 📰 SymfonyPress - TP Symfony

## ✅ Fonctionnalités réalisées

Le projet respecte l'ensemble du cahier des charges :

1.  🔐 **Authentification complète** :
    *   Inscription (`/register`)
    *   Connexion (`/login`)
    *   Déconnexion (`/logout`)
    *   Redirection automatique après login/logout.

2.  📝 **Gestion des articles (CRUD)** :
    *   Création, lecture, modification et suppression d'articles.
    *   Chaque article est **relié à un utilisateur**.

### Tableau des routes principales

| Route                     | Description           | Accès               |
| :------------------------ | :-------------------- | :------------------ |
| `/register`               | Inscription           | Public              |
| `/login`                  | Connexion             | Public              |
| `/logout`                 | Déconnexion           | Authentifié         |
| `/`                       | Accueil (10 derniers) | Public              |
| `/article/new`            | Créer un article      | Authentifié         |
| `/article/{id}`           | Voir un article       | Public              |
| `/article/{id}/edit`      | Modifier un article   | Auteur OU Admin     |
| `/article/{id}/delete`    | Supprimer un article  | Auteur OU Admin     |

3.  🛡️ **Sécurité & ACL** :
    *   Un utilisateur ne peut **modifier ou supprimer QUE ses propres articles**.
    *   **MODÉRATION** : Un administrateur (`ROLE_ADMIN`) peut modifier et supprimer **tous les articles**.
    *   Les boutons "Éditer" et "Supprimer" sont masqués pour les utilisateurs non autorisés.

4.  ✅ **Validation des données** :
    *   Le titre et le contenu des articles sont validés (NotBlank, Length) avant enregistrement.

5.  🔎 **Requête personnalisée** :
    *   L'accueil affiche les **10 derniers articles** via une requête `QueryBuilder` (`findLastArticles`).

6.  🎨 **Design (Bonus)** :
    *   Intégration de **Pico.css** pour un design propre, responsive et minimaliste.

7.  🖼️ **Upload d'images (Bonus A)** :
    *   Possibilité d'ajouter une image de couverture lors de la création/modification d'un article.
    *   Affichage des miniatures en liste et image complète en détail.


---

## 🛠️ Installation & Configuration

### 1. Prérequis
*   PHP 8.2 ou supérieur
*   Composer
*   Serveur MySQL (via Laragon, XAMPP ou Docker)
*   Symfony CLI (recommandé)

### 2. Récupérer le projet
```bash
git clone https://github.com/SafiBougherara/TP_SafiB_Symfony.git
cd TP_SafiB_Symfony
```

### 3. Installer les dépendances
```bash
composer install
```

### 4. Configurer la base de données
Copiez le fichier `.env` en `.env.local` et modifiez la ligne `DATABASE_URL` avec vos identifiants MySQL :

```dotenv
# .env.local
DATABASE_URL="mysql://root:@127.0.0.1:3306/symfony_tp?serverVersion=8.0.32&charset=utf8mb4"
# Si vous avez un mot de passe root : mysql://root:MOT_DE_PASSE@127.0.0.1...
# SI vous utilisez Laragon, le port par défaut est souvent 3306.
```

### 5. Créer la base de données et les tables
```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

*(Optionnel) Pour charger des fausses données (si `doctrine/doctrine-fixtures-bundle` est installé) :*
```bash
php bin/console doctrine:fixtures:load
```

### 6. Lancer le serveur
Avec Symfony CLI (recommandé) :
```bash
symfony serve
```
Ou avec PHP :
```bash
php -S localhost:8000 -t public/
```

Accédez ensuite à : [http://localhost:8000](http://localhost:8000)

---

## 🧪 Tests

**Compte Administrateur (à créer manuellement) :**
Pour tester les accès `/admin`, vous pouvez promouvoir un utilisateur via la commande :
```bash
UPDATE user SET roles = '["ROLE_ADMIN"]' WHERE email = 'admin@example.com';
```

**Compte Utilisateur standard :**
Inscrivez-vous simplement via le formulaire `/register`.

---

## 👤 Auteur
Projet réalisé par **Safi B.** le 15/02/2026.
