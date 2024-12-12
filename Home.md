# Documentation Complète - Classe Fraction

## Table des matières
1. [Spécifications et Implémentation (TP7)](#spécifications-et-implémentation-tp7)
2. [Validation (TP9)](#validation-tp9)
3. [Points bonus](#points-bonus)
4. [Résultats de couverture](#résultats-de-couverture)
5. [Tableaux des valeurs de test](#tableaux-des-valeurs-de-test)

## Spécifications et Implémentation (TP7)

### Commentaires sur l'implémentation
- L'implémentation suit le paradigme orienté objet avec une bonne encapsulation des données
- Utilisation de @property pour l'accès contrôlé aux attributs
- Gestion complète des erreurs via des exceptions personnalisées
- Simplification automatique des fractions dans le constructeur
- Gestion correcte des signes pour les fractions négatives

### Démonstration du code
Le fichier main.py démontre :
- Création et affichage de fractions
- Conversion en nombres mixtes
- Opérations arithmétiques
- Comparaisons
- Vérification des propriétés
- Gestion des erreurs

### Méthodes implémentées
1. Constructeur et propriétés de base:
   - `__init__(num: int, den: int)`
   - `numerator` et `denominator` (propriétés)
   - `__str__()` et `as_mixed_number()`

2. Opérations arithmétiques:
   - Addition (`__add__`)
   - Soustraction (`__sub__`)
   - Multiplication (`__mul__`)
   - Division (`__truediv__`)
   - Puissance (`__pow__`)

3. Méthodes de comparaison:
   - Égalité (`__eq__`)
   - Conversion en float (`__float__`)

4. Méthodes de vérification:
   - `is_zero()`
   - `is_integer()`
   - `is_proper()`
   - `is_unit()`
   - `is_adjacent_to()`
   - `__abs__()`

## Validation (TP9)

### Tests unitaires
La classe de test (`test_fraction.py`) couvre exhaustivement toutes les fonctionnalités :

1. Test du constructeur (`test_init`)
   - Valeurs valides
   - Valeurs par défaut
   - Simplification automatique
   - Gestion du signe
   - Exceptions

2. Test des représentations (`test_str_representation`, `test_mixed_number`)
   - Conversion en chaîne
   - Nombres mixtes

3. Test des opérations arithmétiques (`test_arithmetic_operations`)
   - Toutes les opérations de base
   - Cas spéciaux (division par zéro, etc.)

4. Test des propriétés (`test_properties`, `test_abs`)
   - Méthodes is_*
   - Valeur absolue
   - Fractions adjacentes

## Points bonus
Implémentation de méthodes additionnelles:
- `as_mixed_number()` pour la représentation en nombre mixte
- `is_adjacent_to()` pour vérifier si deux fractions diffèrent d'une fraction unitaire
- Gestion complète des signes et simplification automatique

## Résultats de couverture

### Rapport de couverture détaillé
```
---------- coverage: platform win32, python 3.10.11-final-0 ----------
Name          Stmts   Miss  Cover
---------------------------------
fraction.py     101      1    99%
---------------------------------
TOTAL           101      1    99%
```

### Analyse de la couverture
- **Couverture globale**: 99% (exceptionnelle)
- **Instructions testées**: 100 sur 101
- **Instructions manquantes**: 1
- **Points forts**:
  - Presque tous les chemins d'exécution sont couverts
  - Toutes les méthodes sont testées
  - Les cas d'erreur sont bien vérifiés
  - Les cas limites sont correctement traités

## Tableaux des valeurs de test

### 1. Constructeur (__init__)

| Test Case | Valeurs d'entrée | Résultat attendu | Catégorie |
|-----------|------------------|------------------|------------|
| Valeurs positives normales | num=1, den=2 | Fraction(1,2) | Cas normal |
| Valeurs nécessitant simplification | num=2, den=4 | Fraction(1,2) | Cas normal |
| Numérateur négatif | num=-1, den=2 | Fraction(-1,2) | Cas normal |
| Dénominateur négatif | num=1, den=-2 | Fraction(-1,2) | Cas normal |
| Valeurs par défaut | (aucune) | Fraction(0,1) | Cas normal |
| Dénominateur zéro | num=1, den=0 | ZeroDenominatorError | Cas d'erreur |
| Type incorrect | num="1", den="2" | TypeError | Cas d'erreur |

### 2. Représentation (__str__ et as_mixed_number)

| Test Case | Fraction | Résultat attendu | Catégorie |
|-----------|----------|------------------|------------|
| Fraction simple | Fraction(1,2) | "1/2" | Cas normal |
| Fraction négative | Fraction(-1,2) | "-1/2" | Cas normal |
| Entier | Fraction(4,1) | "4" | Cas spécial |
| Nombre mixte positif | Fraction(5,2) | "2 + 1/2" | Cas normal |
| Nombre mixte négatif | Fraction(-7,2) | "-4 - 1/2" | Cas normal |

### 3. Opérations arithmétiques

| Opération | Test Case | Résultat attendu | Catégorie |
|-----------|-----------|------------------|------------|
| Addition | 1/2 + 1/3 | 5/6 | Cas normal |
| Soustraction | 1/2 - 1/4 | 1/4 | Cas normal |
| Multiplication | 1/2 * 2/3 | 1/3 | Cas normal |
| Division | 1/2 ÷ 2/3 | 3/4 | Cas normal |
| Division par zéro | 1/2 ÷ 0 | DivisionByZeroError | Cas d'erreur |

### 4. Propriétés

| Méthode | Test Case | Résultat attendu | Catégorie |
|---------|-----------|------------------|------------|
| is_integer | 2/1 | True | Cas normal |
| is_proper | 1/2 | True | Cas normal |
| is_unit | 1/3 | True | Cas normal |
| is_zero | 0/5 | True | Cas normal |
| is_adjacent_to | 1/2 et 3/2 | True | Cas normal |