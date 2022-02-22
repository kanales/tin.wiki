# Standard Library

Still a work in progress, some functions might not be implemented/tested.

## Numbers

* `+ : (number...) -> number` computes the addition of the arguments;
* `- : (number...) -> number` subtracts the arguments from the first element;
* `* : (number...) -> number` computes the product of the arguments;
* `/ : (number, number) -> number` performs the division of x and y;
* `abs : (number) -> number` returns the absolute value of its argument;
* `round : (number) -> number`
<!-- * `(exp e x): (number, number) -> number` computes $e^x$ -->
* `< : (number, number) -> bool`
* `> : (number, number) -> bool`
* `<= : (number, number) -> bool`
* `>= : (number, number) -> bool`
* `= : (number, number) -> bool`
* `not : (number) -> bool`

## Data structures

* `len : (list | vector | hash) -> number`
* `list : (any...) -> list`

## Misc

* `null? : (any) -> bool`
* `number? : (any) -> bool`
* `symbol? : (any) -> bool`
