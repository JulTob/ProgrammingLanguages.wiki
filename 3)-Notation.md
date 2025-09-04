Some Choices in languages seem obvious, until you think about them and see some grammar works better for a certain use. 

Examples are provided with alternatives in other notations. Not extensively. 


Different grammar/notation styles in languages:

## Prefix

Process prefixes Elements it acts on.

```math
Σ 2 4 12 29 
```

```text
Sum 2, 4, 12, 29
Add(2,4,12,29)
2+4+12+29
2 4 12 29 + + + 
```

## Postfix

Process follows Elements in consideration.


$$
3 !
$$

```text
Factorial(3)
3·2·1
3 Factorial 
3·2·1
* * 1 2 3
```

## Connectors

Processes act as connector between two Elements.

$$
3 + 5
$$

```text
Sum 3 5
Add(3,5)
3 5 +
+ 3 5

```

## Parenthesis Pyramid

Order of processes follow nesting in parenthesis from exterior to interior. Usually last Parenthesis is omitted.


```text
((3 + 5) / (2 * (1+3)))   →   order defined by nesting
```

## Polish

Process is called, followed by the parameters solved in couples. If the expected Element is a Process, then that one is solved first. It makes a binary tree.

So the Processes more in the left have less preference than those in the right.


```text
/ + 3 5 * 2 + 3 1
```

## Reverse Polish

Elements and processes are called in a stack and solved as encountered. The processes find input from previously defined elements, so it can be solved immediately. It’s memory optimized.
e
The Processes more in the left have MORE preference than those in the right.


```text
1 3 + 2 * 3 5 + /
```

---
