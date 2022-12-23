| MC/DC      | CdP1 | CdP2  | CdP3  | CdP4 | CdP5  | CdP6  | CdP7  | CdP8 | CdP9 | CdP10 | CdP11 |
|------------|------|-------|-------|------|-------|-------|-------|------|------|-------|-------|
| Trabajando | true | true  | false | true | true  | false | false | true | true | false | false |
| CasaPadres | true | false | NULL  | true | false | true  | false | NULL | NULL | true  | false |
| Edad       | 40   | 40    | 40    | 20   | 20    | 20    | 20    | 5    | 5    | 5     | 5     |

El programa comprueba las 3 variables en el orden edad, trabajando, casaPadres, y la edad siempre se comprueba que no pueda tener valores negativos al momento de la creación del objeto cliente por lo que siempre se llega a la comprobación de la siguiente variable en el orden, que seria trabajando. En los casos en los que casaPadres es NULL significa que la decisión que llevaba a revisar esa última variable no se cumplió, y por tanto su valor nos es indiferente.