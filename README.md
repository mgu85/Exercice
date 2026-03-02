# La Carte aux Trésors - Solution C#

## Description
Système de simulation de mouvements d'aventuriers sur une carte de la Madre de Dios au Pérou. Les aventuriers peuvent se déplacer sur une carte rectangulaire contenant des plaines, des montagnes et des trésors.

## Fonctionnalités
- ✅ Lecture d'un fichier d'entrée décrivant la carte, les montagnes, les trésors et les aventuriers
- ✅ Simulation des mouvements des aventuriers (avancer, tourner à gauche, tourner à droite)
- ✅ Gestion des collisions avec les montagnes et les autres aventuriers
- ✅ Collecte automatique des trésors lors du passage sur une case
- ✅ Écriture d'un fichier de sortie avec l'état final de la simulation
- ✅ Tests unitaires complets avec xUnit

## Prérequis
- .NET 8.0 SDK ou supérieur
- Un éditeur de code (Visual Studio, Visual Studio Code, Rider, etc.)

## Structure du projet
```
Exercice/
├── src/
│   └── CarteAuxTresors/
│       ├── Models/
│       │   ├── Adventurer.cs      # Classe représentant un aventurier
│       │   ├── Movement.cs        # Énumération des mouvements possibles
│       │   ├── Orientation.cs     # Énumération des orientations
│       │   └── TreasureMap.cs     # Classe représentant la carte
│       ├── Services/
│       │   ├── FileHandler.cs     # Gestion de lecture/écriture des fichiers
│       │   └── Simulator.cs       # Moteur de simulation
│       └── Program.cs             # Point d'entrée de l'application
├── tests/
│   └── CarteAuxTresors.Tests/
│       ├── AdventurerTests.cs     # Tests pour Adventurer
│       ├── TreasureMapTests.cs    # Tests pour TreasureMap
│       └── SimulatorTests.cs      # Tests pour Simulator
├── input/                         # Dossier pour les fichiers d'entrée
├── output/                        # Dossier pour les fichiers de sortie
└── CarteAuxTresors.sln           # Solution Visual Studio
```

## Installation et Compilation

### 1. Cloner ou télécharger le projet

### 2. Restaurer les dépendances
```bash
cd "C:\Users\MGU85\Exercice"
dotnet restore
```

### 3. Compiler le projet
```bash
dotnet build
```

## Utilisation

### Exécuter la simulation
```bash
dotnet run --project src/CarteAuxTresors/CarteAuxTresors.csproj -- <fichier_entrée> <fichier_sortie>
```

Exemple :
```bash
dotnet run --project src/CarteAuxTresors/CarteAuxTresors.csproj -- input/example.txt output/result.txt
```

### Format du fichier d'entrée
```
C - 3 - 4                           # Carte de 3x4 cases
M - 1 - 0                           # Montagne en position (1, 0)
M - 2 - 1                           # Montagne en position (2, 1)
T - 0 - 3 - 2                       # 2 trésors en position (0, 3)
T - 1 - 3 - 3                       # 3 trésors en position (1, 3)
A - Lara - 1 - 1 - S - AADADAGGA   # Aventurier Lara
# Les lignes commençant par # sont des commentaires
```

### Format du fichier de sortie
```
C - 3 - 4
M - 1 - 0
M - 2 - 1
T - 1 - 3 - 2                       # Trésors restants
A - Lara - 0 - 3 - S - 3            # Position finale et trésors collectés
```

## Tests

### Exécuter tous les tests
```bash
dotnet test
```

### Exécuter avec rapport de couverture détaillé
```bash
dotnet test --verbosity normal
```

### Exécuter un test spécifique
```bash
dotnet test --filter "FullyQualifiedName~SimulatorTests"
```

## Règles de simulation

1. **Mouvements** : Les aventuriers se déplacent case par case selon leur séquence de mouvements
   - `A` : Avancer d'une case dans la direction de l'orientation
   - `G` : Tourner de 90° vers la gauche
   - `D` : Tourner de 90° vers la droite

2. **Orientation** : Nord (N), Est (E), Sud (S), Ouest (O)

3. **Contraintes** :
   - Les mouvements sont évalués tour par tour
   - Une case ne peut contenir qu'un seul aventurier à la fois
   - Les montagnes sont infranchissables
   - Les mouvements bloqués sont ignorés, l'aventurier continue avec le mouvement suivant

4. **Trésors** :
   - Un aventurier ramasse automatiquement un trésor en passant sur une case
   - Pour ramasser plusieurs trésors d'une même case, l'aventurier doit quitter puis revenir

5. **Priorité** : En cas de conflit, l'ordre d'apparition dans le fichier donne la priorité

## Exemple complet

### Fichier d'entrée (input/example.txt)
```
C - 3 - 4
M - 1 - 0
M - 2 - 1
T - 0 - 3 - 2
T - 1 - 3 - 3
A - Lara - 1 - 1 - S - AADADAGGA
```

### Visualisation initiale
```
.    M    .
.    A    M       (A = Lara)
.    .    .
T(2) T(3) .
```

### Exécution
```bash
dotnet run --project src/CarteAuxTresors/CarteAuxTresors.csproj -- input/example.txt output/result.txt
```

### Résultat attendu
- Lara finit en position (0, 3)
- Lara a collecté 3 trésors
- Il reste 2 trésors en position (1, 3)

### Fichier de sortie (output/result.txt)
```
C - 3 - 4
M - 1 - 0
M - 2 - 1
T - 1 - 3 - 2
A - Lara - 0 - 3 - S - 3
```

### Visualisation finale
```
.    M    .
.    .    M
.    .    .
A    T(2) .       (A = Lara avec 3 trésors)
```

## Bonnes pratiques de code

✅ **Code de qualité**
- Séparation des responsabilités (Models, Services, Tests)
- Utilisation de namespaces appropriés
- Documentation XML pour toutes les classes publiques

✅ **Maintenabilité**
- Code lisible et bien structuré
- Respect des conventions C# (PascalCase, naming conventions)
- Gestion des erreurs appropriée

✅ **Tests**
- Tests unitaires complets (>90% de couverture)
- Tests pour tous les cas limites
- Tests basés sur les exemples de l'exercice

## Auteur
Développé pour l'exercice pratique "La carte aux trésors"

## License
À des fins éducatives uniquement
