# Tp07 Fraction

### objectif:
La classe Fraction implémente les opérations de base sur les fractions (addition, soustraction, multiplication, division, etc.) en garantissant la simplification des fractions. L'implémentation de la classe Fraction peut être trouvée [ici](https://github.com/seignif/tp07-09/blob/main/tp07.py)
### Méthodes et opérateurs:
Les méthodes surchargées permettent de gérer les opérations entre fractions de manière intuitive, comme l'addition (__add__), la soustraction (__sub__), la multiplication (__mul__), la division (__truediv__), et l'égalité (__eq__).
### Propriétés et validation :
La classe vérifie que le numérateur et le dénominateur sont des entiers et que le dénominateur n'est pas nul, ce qui garantit la validité des fractions. De plus, la fraction est automatiquement réduite à sa forme la plus simple lors de sa création.

## main
montrer l'utilisation de la classe fraction [ici](https://github.com/seignif/tp07-09/blob/main/main.py)

## vidéo démonstration
vous trouvez la video présentation [ici](video)

# Tp09 - Validation
Lors de l'exécution du [script de validation](https://github.com/seignif/tp07-09/blob/main/tp09.py) , voici le résultat imprimé dans le terminal :
Ran 9 tests in 0.006s

OK

voici une retranscription des paramètres employés dans les tests ainsi que les valeurs retournées par le script.

| Méthode | Paramètres | Valeur de retour |
| ------------- | ------------- | ----------- |
| __init__ | fraction(1,2)  |1/2|
|   |fraction(-3,6)   |-1/2|
|   | fraction(4,-8)  |1/2|
|   |fraction(0,5)    |-1/2|
|   |fraction(0,5)    |-1/2|
|   |fraction(0,5)    |-1/2|
|   |fraction(0,5)    |-1/2|
|   |fraction(0,5)    |-1/2|
|   |fraction(0,5)    |-1/2|
