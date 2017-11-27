**# Qu'est-ce que LatexDragon ?**

LatexDragon est un projet open source ayant pour but la création d'une application permettant la manipulation de formule mathématique sous la forme d'un jeu éducatif.


**# Les objectifs du projet**

Le projet TomDragon a essentiellement pour objectif de reprendre le projet LatexDragon en
remplaçant un parties de son backend par Tom afin de mieux gérer les formules et les
propriétés d’associativité et de commutativité des différentes opérations décrites dans les
règles. Tout ceci sans changer la philosophie du projet LatexDragon.
En effet TOM peut être utilisé pour améliorer l’application des règles en générant toutes les
variantes possibles d’une expression par associativité et commutativité. Ce que l’on veut
c’est que lorsque le serveur test sur une expression quels sont les règles applicables il doit
aussi tester ces règles sur les variantes de l’expression. Par exemple si l’on teste sur a + b les
règles applicables alors on doit aussi les tester sur b + a.

**# Outils utilisé**

LatexDragon est divisé en 2 application, un serveur et un client.

Le client utilise le framework electron permettant de développer une application de bureau en utilisant les technologies du web (javascript, html, css). Le client utilise aussi les api Bootstrap, jQuery et MathJax.

Le serveur est un serveur REST en java utilisant Apache Tomcat et Jersey.