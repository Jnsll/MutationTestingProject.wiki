## Etape de la démarche:
1. création d'un seul mutant 
2. on run les tests
3. est ce que le test fail ?
4. est ce que le test est passé dans notre mutant
5. on reverse le code et on passe mutant suivant


## C'est quoi l'objet mutant ?

création lors du replace
Il stocke ce qu'on avait avant le remplacement
Il stocke par quoi on a remplacé
A quel endroit on modif
Est ce que le test est passé dans notre mutant ?


## Séparation des mutants
On veut lancer les tests sur chaque mutant. 
Ce que l'on a fait pour faire ça : - création classe mutant
 >> à compléter

## Test la mutation (modification du code)
Séance vendredi aprem 17/11
-> création d'une nouvelle classe Mock 
...
 >> à compléter

## Notes
Notre projet ne fonctionne que avec un projet cible maven (à mettre dans les pré-requis)

## Mutation Coverage

On ne peut pas juste mettre un sout après (ou avant) la ligne ou le mutant est exécuté.     
```java
System.out.println("Je passe dans le mutant");
if( x || y < z){
    System.out.println("Je passe dans le mutant"); 
}
```

ici, si x est égale à true, jamais on passera dans y < z. Malgré cela on verra bien les print.

*Première Solution :*     
Insérer directement dans le Bytecode un appel à une fonction qui fait un System.out.println

Fonction : 
```
public void printMutateCoverage();
    Code:
       0: getstatic     #83                 // Field java/lang/System.out:Ljava/io/PrintStream;
       3: ldc           #85                 // String fr.istic.vv.afe.MathAfe:Add:2:ArithMutator
       5: invokevirtual #88                 // Method java/io/PrintStream.println:(Ljava/lang/String;)V
       8: return
```

Appel à la fonction sur une methode compronant un mutant (index 2 : iadd --> isub) :
```     
  public int Add(int, int);
    Code:
       0: iload_1
       1: iload_2
       2: isub
       3: aload_0
       4: invokevirtual #90                 // Method printMutateCoverage:()V
       7: ireturn
```

On peut voir que qu'à l'index 4 on fait l'appel à la fonction générer printMutateCoverage juste après le mutant isub.     
*Problème* :    
l'appel à la fonction modifie la pile. Dans notre exemple, le ireturn retourne ce que renvoie l'appel de fonction  printMutateCoverage.

*Solution* :    
Pour résoudre le problème de la pile dans le cas d'un mutant comparaison, on peut remplacer *valeur operator valeur* par un appel à une fonction renvoyant un boolean. Dans la méthode générer on aura un print et un return de *valeur operator valeur*    

Exemple : 
```java
...
if( x || printMutateCoverage(y,z)){
    ...
}

public boolean printMutateCoverage(int y, int z){
    System.out.println("fr.istic.vv.elo.EloComparison:2:ComparisonMutator");
    return y < z;
}
```

Il faudrait prévoir tout les cas des paramètres entrant de la fonction printMutateCoverage (int, Integer, float, ... )     
     
Dans le cas des opérateurs arithmétique :    

```java
...
if( x || y < z ){
    return printMutateCoverage(i , j);
}

public int printMutateCoverage(int i, int j){
    System.out.println("fr.istic.vv.elo.EloComparison:8:ArithMutator");
    return i - j;
}
```