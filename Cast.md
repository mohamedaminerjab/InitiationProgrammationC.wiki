# L'opérateur de Cast
S'il le souhaite, le programmeur peut forcer la conversion d'une expression quelconque dans un type de son choix, à l'aide d'un
opérateur un peu particulier nommé en anglais "cast".

Si, par exemple, n et p sont des variables entières, l'expression :

- (double) ( n/p )

aura comme valeur celle de l'expression entière n/p convertie en double.

La notation (double) correspond en fait à un opérateur unaire dont le rôle est d'effectuer la conversion dans le type double de
l'expression sur laquelle il porte. Notez bien que cet opérateur force la conversion du résultat de l'expression et non celle des
différentes valeurs qui concourent à son évaluation. Autrement dit, ici, il y a d'abord calcul, dans le type int, du quotient de n par p ;
c'est seulement ensuite que le résultat sera converti en double. Si n vaut 10 et que p vaut 3, cette expression aura comme valeur 3.

D'une manière générale, il existe autant d'opérateurs de "cast" que de types différents (y compris les types dérivés que nous
rencontrerons ultérieurement11). Leur priorité élevée (voir tableau en fin de chapitre) fait qu'il est généralement nécessaire de placer
entre parenthèses l'expression concernée. Ainsi, l'expression :
- (double) n/p

conduirait d'abord à convertir n en double ; les règles de conversions implicites amèneraient alors à convertir p en double avant qu'ait
lieu la division (en double). Le résultat serait alors différent de celui obtenu par l'expression proposée en début de ce paragraphe
(avec les mêmes valeurs de n et de p, on obtiendrait une valeur de l'ordre de 3.33333....).

Bien entendu, comme pour les conversions forcées par une affectation, toutes les conversions numériques sont réalisables par un
opérateur de "cast", mais le résultat en est plus ou moins satisfaisant (revoyez éventuellement le paragraphe précédent).