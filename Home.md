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



