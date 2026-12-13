# AutoLoc API

API REST de gestion d'une agence de location de véhicules, développée en Java avec Spring Boot dans le cadre des workshops AutoLoc (ECE Paris, MSc 1).

## Technologies

- Java 17
- Spring Boot 4 (Web MVC, Data JPA, Validation)
- MySQL
- Lombok
- Maven

## Modèle de données

- `Vehicule` : immatriculation, marque, modèle, catégorie, tarif journalier, statut
- `Agence` : nom, ville, adresse, téléphone
- `CategorieVehicule` : CITADINE, BERLINE, SUV, UTILITAIRE
- `StatutVehicule` : DISPONIBLE, LOUE, MAINTENANCE

## Lancer le projet

1. Démarrer un serveur MySQL en local (port 3306). La base `autoloc_db` est créée automatiquement.
2. Définir les identifiants de la base dans les variables d'environnement `DB_USERNAME` et `DB_PASSWORD` (par défaut : `root`, sans mot de passe).
3. Lancer l'application :

```bash
./mvnw spring-boot:run
```

## Avancement

- Workshop 1 : initialisation du projet Spring Boot et entité `Vehicule`
- Ajout de l'entité `Agence`
