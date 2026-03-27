This wiki is updated for version 1.1.4

## Overview
The StrEq Mod is a Minecraft utility mod that allows you to evaluate mathematical and logical formulas represented as strings. With this mod, you can dynamically calculate results from formulas entered as strings (e.g., "2x - sin(pi/y) * 3 + 2^z + z!") without manually coding the logic to parse and evaluate the expressions.

## Installation
### Common
```java
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation "com.github.B4nduty:streq:v${streq}"
}
```
### Fabric
```java
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    include implementation("com.github.B4nduty:streq:v${streq}")
}
```
### Forge
```java
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation "com.github.B4nduty:streq:v${streq}"
    jarJar("com.github.B4nduty:streq:v${streq}") {
        transitive = false
    }
}
```


## Function
### Evaluate Formula Example
Here’s an example of how to use StrEq to evaluate a formula. This method will define a formula, create a map of variables, and then create a new instance of StrEq, then just do StrEq#evaluate to evaluate the formula.

```java
public double evaluateFormula() {
    // Define the formula to evaluate
    String formula = "2x - sin(pi/y) * 3 + 2^z + 4*logb(x,y) + 2*(2z+2)";
    
    // Map containing variable names and their corresponding values
    Map<String, Double> variables = new HashMap<>();
    variables.put("x", 4d);
    variables.put("y", 2d);
    variables.put("z", 5d);

    StrEq strEq = new StrEq();

    // Call StrEq.evaluate to evaluate the formula and return the result
    return strEq.evaluate(formula, variables);
}
```

StrEq also allows complex formulas such as:

$$\sum_{n=1}^{5} \mathbb{I}(n)$$

$$\sum_{n=1}^{5} \begin{cases} \displaystyle\prod_{i=1}^{n} (i \cdot x) & \text{if } n \equiv 0 \pmod 2 \\ \sin\left(\frac{n\pi}{2}\right) \cdot \frac{n!}{\displaystyle\sum_{k=1}^{n} k^2} & \text{if } n \equiv 1 \pmod 2 \end{cases}$$

You don't need to understand this formula, you just need to know that it works.

```java
public double evaluateFormula() {
    // Define the formula to evaluate
    String formula = "sum(1, 5, 'n', 'if(n % 2 == 0, prod(1, n, \"i\", \"i * x\"), sin(n * pi / 2) * (n! / sum(1, n, \"k\", \"k^2\")))')";
    
    // Map containing variable names and their corresponding values
    Map<String, Double> variables = new HashMap<>();
    variables.put("x", 2d);

    StrEq strEq = new StrEq();

    // Call StrEq.evaluate to evaluate the formula and return the result
    return strEq.evaluate(formula, variables);
}
```
## Supported Functions and Operators
**Operators:** 
The engine follows standard mathematical order of operations:
1. Factorial: ! (e.g., 5!)
2. Exponentiation: ^
3. Multiplication/Division/Modulo: *, /, %
4. Addition/Subtraction: +, -
5. Comparison: == (Returns 1.0 for true, 0.0 for false)

**Constants:** 
- pi
- e
- phi

**Mathematical Functions:** 
- sin(x)
- cos(x)
- tan(x)
- arcsin(x)
- arccos(x)
- arctan(x)
- sqrt(x)
- log(x)
- ln(x)
- logb(b, n) Logarithm of n with base b
- lcm (Least Common Multiple)
- gcd (Greatest Common Divisor)
- ! (factorial)
- abs (absolute value)
- if(c, t, f) If c > 0, returns t, else returns f

**Iterators:**
- sum(start, end, "variable_name", "expression")
- prod(start, end, "variable_name", "expression")
> The variable name and the sub-expression must be wrapped in (\\").

**Parentheses:** ( ) to group expressions

### Error Handling
The engine throws standard Java exceptions for common errors:
- IllegalArgumentException: Thrown for unknown variables, undefined functions, or mismatched parentheses.
- IllegalStateException: Thrown for stack underflows (e.g., 5 + * 3).

Ensure that all formulas are valid and that any variables used are defined in the variables map.

## Custom Functions
You can extend the engine with your own logic:
```java
StrEq engine = new StrEq();

// Add a function 'cube' that takes 1 argument
engine.addCustomFunction("cube", 1, args -> Math.pow(args.get(0), 3));

double val = engine.evaluate("cube(3)", Map.of()); // Returns 27.0
```

Maybe StrEq can't handle a custom function, if that's the case, report it to the official Discord <https://discord.gg/Tx24vBa8ez>

## License
This project is licensed under All Rights Reserved (ARR). Redistribution or modification of this project is not permitted without explicit permission from the creator.
