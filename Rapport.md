Notre projet comporte 4 mutators :
* remplace le corps des méthodes boolean par return true
* supprimer le corps des méthodes void
* remplace les opérations arithmétiques  

| Original       |    Après Mutation     | 
| ------------- | -------------   | 
| +       |     -| 
| -     |      + |
| *        |      /     | 
| /        |     *     | 

* remplace les opérations de comparaison    

| Original       |    Après Mutation     | 
| ------------- | -------------   | 
| >       |     >= | 
| >=     |      > |
| <        |      <=     | 
| <=        |     <     | 
## Etape de la démarche:
1. build le projet cible
2. on parcourt le code et on récolte une liste de mutant
3. Pour chaque mutant, on applique le mutant
4. Changement du code
5. Lancement des tests du projet cible
6. Si il y a des erreurs, le mutant est "killé"
7. On revient à la normal dans le code

## Notes
Notre projet ne fonctionne qu'avec un projet cible maven 

## Mutation Coverage

On ne peut pas juste mettre un print après (ou avant) la ligne ou le mutant est exécuté.     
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
    return i - j;
}

public boolean printMutateCoverage(int y, int z){
    System.out.println("nameClass:nameMethod:index:ComparisonMutator");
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
    System.out.println("nameClass:nameMethod:index:ComparisonMutator");
    return i - j;
}
```

## Javassist : 

Nous avons rencontré un bug important lors de l’exécution de nos mutants sur des projets conséquent. Cela concerne uniquement les mutators qui touchent directement le byte code (Comparaison et arithmétique).
 
Le Byte Code entre le scan (pour récupérer les index) et lors de la mutation avait changé.

Source du bug : 
Au moment du retour à la normal après le lancement des tests, la méthode est replacé par une copie fait avant la mutation. On se retrouve donc avec le code initial sans mutation.
Le problème ici c'est que la copy n'est pas conforme.
CtNewMethod.copy ne renvoie pas le même byte code.    
https://jboss-javassist.github.io/javassist/html/javassist/CtNewMethod.html#copy-javassist.CtMethod-javassist.CtClass-javassist.ClassMap-

Il y a exactement le même problème avec le setCodeAttribute et getCodeAttribute de MethodInfo   
https://jboss-javassist.github.io/javassist/html/javassist/bytecode/MethodInfo.html#setCodeAttribute-javassist.bytecode.CodeAttribute-

la sortie d'une methode avant copy
```
0: iload_3
1: i2d
2: invokestatic #53 = Method org.apache.commons.math4.util.FastMath.sqrt((D)D)
5: dstore 4
7: dload_1
8: dload 4
10: dmul
11: dstore 6
13: dload_1
14: dload_1
15: dmul
16: iload_3
17: i2d
18: dmul
19: dstore 8
21: dload 8
23: dload 8
25: dmul
26: dstore 10
28: dload 10
30: dload 8
32: dmul
33: dstore 12
35: dload 10
37: dload 10
39: dmul
40: dstore 14
42: dconst_0
43: dstore 16
45: dconst_0
46: dstore 18
48: dconst_0
49: dstore 20
51: dconst_0
52: dstore 22
54: ldc2_w #55 = int 9.869604401089358
57: ldc2_w #57 = int 8.0
60: dload 8
62: dmul
63: ddiv
64: dstore 24
66: iconst_1
67: istore 26
69: iload 26
71: ldc #59 = int 100000
73: if_icmpge 127
76: iconst_2
77: iload 26
79: imul
```

la sortie après avoir remplacé par la copy
```
0: iload_3
1: i2d
2: invokestatic  #306                // Method org/apache/commons/math4/util/FastMath.sqrt:(D)D
5: dstore        4
7: dload_1
8: dload         4
10: dmul
11: dstore        6
13: dload_1
14: dload_1
15: dmul
16: iload_3
17: i2d
18: dmul
19: dstore        8
21: dload         8
23: dload         8
25: dmul
26: dstore        10
28: dload         10
30: dload         8
32: dmul
33: dstore        12
35: dload         10
37: dload         10
39: dmul
40: dstore        14
42: dconst_0
43: dstore        16
45: dconst_0
46: dstore        18
48: dconst_0
49: dstore        20
51: dconst_0
52: dstore        22
54: ldc2_w        #307                // double 9.869604401089358d
57: ldc2_w        #309                // double 8.0d
60: dload         8
62: dmul
63: ddiv
64: dstore        24
66: iconst_1
67: istore        26
69: iload         26
71: ldc_w         #311                // int 100000
74: if_icmpge     128
77: iconst_2
78: iload         26
80: imul
```

On constate une différence à l'instruction 71. 
On se retrouve avec un décalage d'index. Nos mutants ne comporte plus le bon index.
Pour résoudre le problème, nous n'appliquons pas la copie lors du retour à la normal. Nous appliquons une deuxième fois le mutant et nous nous retrouvons avec le byte code inchangé.  Cela est uniquement valable pour les mutators qui touchent au byte code. Les mutators Void et Boolean gardent l'ancienne stratégie de remplacement. 