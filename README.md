# 📦 Application de Gestion de Stock

Une application desktop robuste pour gérer efficacement votre inventaire de stock, développée en **Java** avec une interface graphique intuitive.

## 📋 Table des matières

- [Caractéristiques](#-caractéristiques)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Architecture](#-architecture)
- [Technologies](#-technologies)
- [Contribution](#-contribution)
- [Licence](#-licence)

## ✨ Caractéristiques

✅ **Gestion d'inventaire** - Ajoutez, modifiez et supprimez des produits  
✅ **Suivi des stocks** - Surveillance en temps réel des niveaux de stock  
✅ **Génération de rapports** - Créez des rapports visuels et statistiques  
✅ **Base de données MySQL** - Persistance des données sécurisée  
✅ **Interface graphique** - Interface Swing conviviale et intuitive  
✅ **Tests unitaires** - Suite de tests JUnit pour la qualité du code  

## 🔧 Prérequis

Avant de commencer, assurez-vous d'avoir les éléments suivants installés sur votre système :

- **Java JDK 21** ou supérieur
- **Maven 3.6+** (pour la gestion des dépendances et la compilation)
- **MySQL 8.0+** (pour la base de données)
- **Git** (optionnel, pour cloner le repository)

## 🚀 Installation

### 1. Cloner le repository

```bash
git clone https://github.com/ktapsoba14-byte/Application-de-gestion-de-stock.git
cd Application-de-gestion-de-stock
```

### 2. Configurer la base de données MySQL

Créez une base de données pour l'application :

```sql
CREATE DATABASE gestion_stock;
USE gestion_stock;
```

Ensuite, exécutez les scripts SQL nécessaires pour créer les tables (à ajouter dans le projet).

### 3. Configurer les paramètres de connexion

Mettez à jour les paramètres de connexion MySQL dans le fichier de configuration de l'application.

### 4. Compiler le projet

```bash
mvn clean compile
```

### 5. Construire le projet

```bash
mvn package
```

### 6. Exécuter l'application

```bash
mvn exec:java@run
```

Ou directement avec Java :

```bash
java -jar target/Projet-1.0-SNAPSHOT.jar
```

## 💻 Utilisation

### Interface principale

L'application dispose d'une interface graphique intuitive permettant de :

1. **Consulter le stock** - Afficher la liste de tous les produits
2. **Ajouter un produit** - Créer une nouvelle entrée d'inventaire
3. **Modifier un produit** - Mettre à jour les informations existantes
4. **Supprimer un produit** - Retirer des articles du stock
5. **Générer des rapports** - Visualiser des statistiques et graphiques

### Exemples de code

```java
// Exemple de connexion à la base de données
// (À adapter selon votre implémentation)
```

## 🏗️ Architecture

```
Application-de-gestion-de-stock/
├── src/
│   ├── main/java/
│   │   └── com/mycompany/projet/
│   │       ├── models/          # Modèles de données
│   │       ├── views/           # Interfaces graphiques
│   │       ├── controllers/      # Logique applicative
│   │       └── Projet.java       # Point d'entrée
│   └── test/java/
│       └── ...                   # Tests unitaires
├── pom.xml                       # Configuration Maven
└── README.md                     # Documentation
```

## 🛠️ Technologies

| Technologie | Version | Utilisation |
|-------------|---------|------------|
| **Java** | 21 | Langage de programmation principal |
| **Maven** | 3.6+ | Gestion des dépendances et build |
| **MySQL** | 8.0+ | Base de données |
| **Swing** | JDK 21 | Framework GUI |
| **JFreeChart** | 1.5.5 | Génération de graphiques et rapports |
| **JUnit Jupiter** | 5.10.3 | Framework de tests |

## 📦 Dépendances principales

- `mysql-connector-java` - Driver MySQL pour Java
- `jfreechart` - Création de graphiques et diagrammes
- `junit-jupiter` - Framework de tests unitaires
- `AbsoluteLayout` - Layout manager pour Swing

## ✅ Tests

Pour exécuter les tests unitaires :

```bash
mvn test
```

Pour exécuter les tests avec couverture :

```bash
mvn test jacoco:report
```

## 🐛 Dépannage

### Erreur de connexion MySQL
- Vérifiez que MySQL est démarré
- Vérifiez les paramètres de connexion (host, port, utilisateur, mot de passe)
- Vérifiez que la base de données `gestion_stock` existe

### Erreur de dépendances
```bash
mvn clean install -U
```

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Créez une branche (`git checkout -b feature/AmazingFeature`)
2. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
3. Poussez vers la branche (`git push origin feature/AmazingFeature`)
4. Ouvrez une Pull Request

## 📝 Licence

Ce projet est un projet académique/personnel. Consultez le fichier LICENSE pour plus de détails.

## 📧 Contact

Pour toute question ou suggestion, n'hésitez pas à ouvrir une issue sur GitHub.

---

**Créé par :** ktapsoba14-byte  
**Date de création :** Février 2026  
**Dernier mis à jour :** Août 2026
