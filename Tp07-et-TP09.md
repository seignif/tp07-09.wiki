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
vous trouvez la video présentation [ici](https://github.com/seignif/tp07-09/blob/main/videoTp07.mkv)

# Tp09 - Validation
Lors de l'exécution du [script de validation](https://github.com/seignif/tp07-09/blob/main/tp09.py) , voici le résultat imprimé dans le terminal :

Ran 17 tests in 0.016s

OK
# code coverage
![image](https://github.com/user-attachments/assets/4d5c7eda-5840-4a55-94ca-f5efdc4c6016)


voici une retranscription des paramètres employés dans les tests ainsi que les valeurs retournées par le script.

| Méthode | Paramètres | Valeur de retour |
| ------------- | ------------- | ----------- |
| __init__ | Fraction(1,2)  |1/2|
|   |Fraction(-3,6)   |-1/2|
|   |Fraction(4,-8)   |1/2|
|   |Fraction(0,5)    |-1/2|
|   |Fraction(1,0)    |-1/2|
|__add__|Fraction(1,2) + Fraction(1,3)    |5/6|
|   |Fraction(1,2) + Fraction(-1,2)   |0|
|__sub__|Fraction(1,2) - Fraction(1,3)    |1/6|
|   |Fraction(1,2) + Fraction(-1,2)   |0|
|__mul__|Fraction(1,2) * Fraction(2,3)   |1/3|
|__truediv__   |Fraction(1,2)/Fraction(2,3)|3/4|
|   |Fraction(1,2)/Fraction(0,1)   |exception|
|__pow__|Fraction(2,3)**2|4/9|
|       |Fraction(2,3)**-1|3/2|
|__float__|Fraction(1,2)|0.5|
|is_zero|fraction(0,1)|true|
|is_integer|fraction(4,2)|true|
|is_proper|Fraction(1,2)|true|
|is_unit|Fraction(1,3)|true|
|is_adjacent_to|Fraction(1,2) adjacente à Fraction(1,3)|true|

## vidéo

la vidéo se trouve [ici](https://github.com/seignif/tp07-09/blob/main/videoTp09.mkv)

