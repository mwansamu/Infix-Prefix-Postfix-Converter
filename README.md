Infix to Postfix and Prefix Converter

*Name:* Mwansa Mubanga  
*Student Number:* 202405690  
*Course:* Data Structures

i) Workflow

1. *Input*: Take infix expression a+b*(c^d-e)
2. *Convert to Postfix*: Scan left to right, use stack for operators based on precedence ^ > * / > + -
3. *Convert to Prefix*: Reverse infix, swap brackets ( with ), get postfix, reverse result  
4. *Output*: Display infix, postfix abcd^e-*+, and prefix +a*b-^cde

ii) Pseudocode

*Infix to Postfix:*

FUNCTION infixToPostfix(infix):
    stack = empty, postfix = ""
    FOR each character ch in infix:
        IF ch is operand: append ch to postfix
        IF ch is '(': push to stack
        IF ch is ')': 
            WHILE http://stack.top != '(':
                pop stack to postfix
            pop '(' from stack
        IF ch is operator:
            WHILE stack not empty AND precedence(stack.top) >= precedence(ch):
                pop stack to postfix
            push ch to stack
    WHILE stack not empty:
        pop stack to postfix
    RETURN postfix

*Infix to Prefix:*

FUNCTION infixToPrefix(infix):
    reversed = REVERSE(infix)
    FOR each character in reversed:
        swap '(' with ')' 
    postfix = infixToPostfix(reversed)
    prefix = REVERSE(postfix)
    RETURN prefix

iii) Java Program
See ExpressionConverter.java file in this repository.

*To compile and run:*
```bash
javac ExpressionConverter.java
java ExpressionConverter


Sample Output:
Infix:   a+b*(c^d-e)
Postfix: abcd^e-*+
Prefix:  +a*b-^cde
