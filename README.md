# Programmation dynamique par réflexion dans une architecture Microservices

Ce projet est un TP Java illustrant la programmation dynamique via l'**API de réflexion** (`java.lang.Class`, `Constructor`, `Method`) et l'**injection de dépendances manuelle** dans le contexte d'une architecture microservices.

## Structure du projet

```text
├── config.txt                  # Configuration des classes à charger dynamiquement
└── src/
    ├── dao/
    │   ├── IDao.java           # Interface de persistance
    │   └── DaoImpl.java        # Implémentation concrète
    ├── metier/
    │   ├── IMetier.java        # Interface métier
    │   └── MetierImpl.java     # Implémentation métier (dépend de IDao)
    └── presentation/
        └── Presentation2.java  # Conteneur de chargement dynamique
```

## Prérequis

- Java JDK 11 ou supérieur

## Compilation et exécution

```bash
# Compiler les fichiers sources
javac -encoding UTF-8 -d out src/dao/*.java src/metier/*.java src/presentation/*.java

# Exécuter l'application
java -cp out presentation.Presentation2
```

## Résultat attendu

```text
[CONTAINER] DAO instancié : dao.DaoImpl
[CONTAINER] Métier instancié : metier.MetierImpl
[DAO] Récupération de la valeur depuis la source de données...
[METIER] Calcul effectué. Résultat : 200.0
Résultats = 200.0
```
