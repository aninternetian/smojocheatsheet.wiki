Your go-to cheat sheet for the [Smojo programming language](https://smojo.ai/academy.html).

# Basics

## Words
Words or literals
Words - can do things. Eg,

```
\ commonly used words

+
.
cr \ carriage return (new line)
```
Literals - push themselves onto the stack. Eg,
```
\ literals
"Hello smojo"
1
2
```

## Numbers
Two types of numbers, integers and reals
Integers - whole numbers, negative numbers
Reals -  both whole and fractional numbers

![Numbers](https://imgur.com/bF9Up8s.jpg)

## Math
![Math](https://imgur.com/0RdFWyQ.jpg)

### Logical operators
![Logical operators](https://imgur.com/dvgPMtF.jpg)

## Making new words
Each word has a name and an action
eg: cr
cr = name
New line = action

### The way of the Smojo
*Beginners create Messy words -*  
*words that do many things,*  
*words that are hard to change,*  
*words that can't be re-used elsewhere.*


*Some break down their Messy words -*  
*combinations of simpler, re-usable gems!*  
*This makes building new programs easier and also a joy.*


*But this takes patience even for the experienced.*

## Working with different modes
Interpretation: 
Words are executed from left to right

Compilation:
- Starts at : and stops at ;
- Words not executed
- Only immediate executed

```
\ to create a word in compilation mode

: \ start
; \ stop


immediate \ immediately executed

\ Some immediate words
(
|
|.
loop

```

## Stack words
![Stack words](https://imgur.com/UyvTcKK.jpg)

### More Stack Words
![More Stack Words](https://imgur.com/gTgQyLc.jpg)

### The Return Stack
Often used for temporary storage of items

![The Return Stack](https://imgur.com/xoItNAH.jpg)

## Conditionals

```
\ can only be used in compilation mode

IF    \ check to see if something is true or not
THEN  \ used at the end of an if statement
ELSE  \ execute if something fails the if statements
```

IF THEN pairs  
IF reads the top of the stack  
If the item is true, then the stuff between IF and THEN is executed  
If the item is false, then execution continues after THEN  

Else included  
IF reads the top of the stack  
If the item is true, then the stuff between IF and ELSE is executed  
If the item is false, then the stuff between ELSE and THEN is executed  
Then execution continues after THEN
