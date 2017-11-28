## Link
* http://pitest.org/
* https://github.com/Software-Testing/Project-2017-2018
* https://jboss-javassist.github.io/javassist/tutorial/tutorial2.html
* https://en.wikipedia.org/wiki/Java_bytecode_instruction_listings
* https://jboss-javassist.github.io/javassist/html/constant-values.html#javassist.bytecode.Opcode.AALOAD


## Javassist
Changer le bytecode du projet cible   
Lancer certains tests depuis le projet Javassist   
Récupérer les résultats   

## TODO
Maven Plugin   
cobertura    (http://www.mojohaus.org/cobertura-maven-plugin/)

## Indus Tools

* Jenkins 
* Travis 

## Mutation operators

- [ ] Replace the boolean expression of a conditional instruction by false and, in a second moment by true.
- [ ] Remove all instructions in the body of a void method.
- [x] Replace the body of a boolean method by a single return true (or return false) instruction.
- [x] Perform the following operator substitution in the context of arithmetic expressions
- [ ] Remove an arbitrary part of a boolean expression. For example: a && !b could become a or !b
- [ ] Replace one method call by a predefined value.
- [ ] In the presence of an integer constant x, replace it by x+1, x-1, 2*x and x/2
- [x] Replace a comparison operator by another given
- [ ] Replace the right part of an assignment by a predefined value


# TODO
- [ ] Improve output
- [ ] Think about what can be done to improve the user experience
- [ ] Think of a way to measure if the tests done by the source project are useful


# Issue Javassist 

Notre projet, nous cherchons à modifier le bytecode d'un autre projet (commons-maths). 
Nous utilisons le CodeIterator pour parcourir le bytecode afin de récupérer les endroits ou on veut modifier 
le bytecode.

Le problème : lors du parcours de la classe org.apache.commons.math4.stat.inference.KolmogorovSmirnovTest du projet (https://github.com/apache/commons-math) dans la méthode "pelzGood(double, int)", [comparer la liste des deux bytecodes]

sortie de la commande "javap -c KolmogorovSmirnovTest.class > text.txt" : 

public double pelzGood(double, int);
   Code:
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
     81: iconst_1
     82: isub
     83: i2d
     84: dstore        22
     86: dload         24
     88: dneg
     89: dload         22
     91: dmul
     92: dload         22
     94: dmul
     
VS

la sortie générée par notre projet avec le CodeIterator (add our code)

0: iload_3
1: i2d
2: invokestatic
5: dstore
7: dload_1
8: dload
10: dmul
11: dstore
13: dload_1
14: dload_1
15: dmul
16: iload_3
17: i2d
18: dmul
19: dstore
21: dload
23: dload
25: dmul
26: dstore
28: dload
30: dload
32: dmul
33: dstore
35: dload
37: dload
39: dmul
40: dstore
42: dconst_0
43: dstore
45: dconst_0
46: dstore
48: dconst_0
49: dstore
51: dconst_0
52: dstore
54: ldc2_w
57: ldc2_w
60: dload
62: dmul
63: ddiv
64: dstore
66: iconst_1
67: istore
69: iload
71: ldc
73: if_icmpge
76: iconst_2
77: iload
79: imul
80: iconst_1
81: isub
82: i2d
83: dstore
85: dload
87: dneg
88: dload
90: dmul
91: dload
93: dmul


On constate une différence à l'instruction 71, 
Can you explain us why there are a difference ? is it a bug ?


https://cs.au.dk/~mis/dOvs/jvmspec/ref-_ldc_w.html
