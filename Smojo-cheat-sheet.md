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

What happens in the main stack and return stack for >R, R>, R@ and RDROP.

![What happens behind](https://imgur.com/8XMh0BY.jpg)

## Conditionals

```
\ can only be used in compilation mode

IF    \ check to see if something is true or not
THEN  \ used at the end of an if statement
ELSE  \ execute if something fails the if statements
```

IF THEN pairs
1. IF reads the top of the stack
1. If the item is true, then the stuff between IF and THEN is executed
1. If the item is false, then execution continues after THEN

Else included
1. IF reads the top of the stack
1. If the item is true, then the stuff between IF and ELSE is executed
1. If the item is false, then the stuff between ELSE and THEN is executed
1. Then execution continues after THEN

### Multilevel Conditionals
(looks similar to switches)

```
->          \ if
|           \ then
otherwise   \ true ->
```

## Text and strings
![Text and strings](https://imgur.com/wWhD1Zy.jpg)

## Time
![Time](https://imgur.com/f99yXBH.jpg)

## Tuples
An array - a finite ordered list of elements

![Tuples](https://imgur.com/UZSSD7c.jpg)

## XTs
An XT contains the following information:  
1. The Word's code section that performs the action
1. The Word's data section
1. An indicator if the Word is immediate.

```
\ ticks suppresses the execution of a word rather putting that word's action

'      \ interpretation or compilation mode
[‘]    \ immediate word, compilation mode only

execute \ to run the XT
```

## Locals
Best practices
- Words should not use more than 2 or 3 items on the stack
- Use [stack words](https://github.com/aninternetian/smojocheatsheet/wiki/Smojo-cheat-sheet#stack-words)

```
\ Assigning names to items on the stack

{ \ items popped off the stack
} \ closing, assignments stop
```

A few things to note:

- The items are popped off the stack by { , assigning them to your locals until the closing } is encountered
- Locals are only valid in the immediate environment of the Word in which they are made. That's why they are called "locals", because they are local to the word in which they are defined
- You may create locals anywhere within your Word's definition

### A warning
Best practices
- If your word uses more than 3 items on the stack, that is sometimes a sign that your program is badly designed. Try to split your word into multiple words, each using 3 items or less from the stack. This process is called refactoring
- Ask yourself the use/non-use of locals makes your Word easier to understand. Always strive for clarity
- Locals are usually not needed in Smojo unlike other programming languages

## Quotations and Closures
A few points
- A quotation defines a word with no name
- Produces an XT with no name
- Nameless XTs produced from Quotations are called closures
- Apart from the "namelessness", there is absolutely no difference between closures and ordinary XTs

![Quotations and Closures](https://imgur.com/FVivYS8.jpg)

## Sequences

```
\ a list (possibly infinite) which is accessed sequentially with the words

HEAD                 \ accesses the head/first item on the list
TAIL                 \ accesses the remainder of the list without its head

HEAD ( seq -- * )    \ puts the first item from the sequence on the stack
TAIL ( seq -- seq )  \ puts the tail of the sequence (without the head) on stack

.LIST ( seq --  )    \ display sequence
NIL                  \ puts an empty list on the stack

CONS ( seq * -- seq ) \ adds a head to a sequence and requires two arguments
seq                   \ the first argument is the target sequence
*                     \ the second argument is the new head to be added

... ( a b -- seq )    \ build a sequence of numbers
\ requires 2 arguments and the elements inside the sequence follow the arithmetic progression defined by them

\ The following words can also help you with sequences
NIL? ( seq -- f )     \ tests if the sequence is equal to the special empty list called NIL
EMPTY? ( seq -- f )    \ tests if the sequence is empty (this is different from NIL?)
SEQ?                   \ tests if the item on the top of the stack is a sequence
```

### Truncating a Sequence

```
TAKE ( seq n -- seq ) \ takes only the first N elements from a sequence
TAKE-WHILE            \ uses an XT to determine if it should accept further elements from the input list
```

### Lazy Nature of Infinite Sequences
Some points:
- all infinite sequences are lazy
- it does not place every elements immediately onto the stack or anywhere in the program
- Instead, an object describing the infinite sequence is placed onto the stack

```
\ constructs a sequence one element at a time
.LIST
HEAD
```

## Hashes
A collection of unique keys and their corresponding values in pairs

```
# ( -- # )               \ creates an empty hash on the stack
#! ( k v # -- )          \ writes a key-value pair into an existing hash
\ requires three arguments: key (k), value (v) and the target hash (#)
#@ ( k # -- v )          \ returns a matching value given its key
NULL ( -- null )         \ the result of a special object if the key is not on the hash
NULL? ( * -- f )         \ test if it returns null
#CONTAINS? ( k # -- f )  \ test for the presence of a key-value pair on a hash, returns TRUE or FALSE

#DROP ( k # -- )         \ removes a key-value pair from the hash, requires two arguments: key and the target hash table
```

![Hashes](https://imgur.com/KC1UtvC.jpg)

# Immediate

## Local Words

Let local variables create local words
- Bind the XT to a local variable as usual using { and }, then use EXECUTE to run it as needed
- Use the word ~ to convert the XT to a local word instead so that it is run when called. This is the preferred method

## Higher Order Functions
Higher-order functions refer specifically to words that enable implicit loops

```
\ consider the following three words:

NATURAL-SUM   \ computes the sum of natural numbers (i.e. 1 + 2 + 3 + ...)
CUBE-SUM      \ computes the sum of the cubes of natural numbers (i.e. 13 + 23 + 33 + ... )
HARMONIC-SUM  \ computes the sum of the reciprocals of natural numbers (i.e. 1 ⁄ 1 + 1 ⁄ 2 + 1 ⁄ 3 + ... )
```

These three words share a couple of common patterns:
- They sum the terms in a sequence
- The last two words form this sequence by transforming the natural numbers (1,2,3,...) through the consistent application of a word (i.e., [: dup dup * * ;] for CUBE-SUM and [: 1 swap /. ;] for HARMONIC-SUM)

Seen this way, we would then prefer to have:
- A word which expresses the concept of summation of a sequence (instead of having to repeat summation loops three times).
- A word that expresses the concept of transforming a sequence into a new one (again, instead of having to repeat the transformation in a loop.)

Words which accomplish these looping tasks are known in Smojo as "higher order functions" (HOF)

### Composability
When writing your Smojo programs, always choose designs that preserve or enhance composibility of words.

This design helps us:
- During testing, by giving us a "toolbox" of words to experiment with through composition
- Design "one-off" combination words that might not be used again
- Build new functionality using words across multiple levels, optimize for speed by selecting more efficient combinations

### Laziness
- Higher order functions are very useful as they are able to transform, consolidate or combine sequences
- Lazy functions only perform their task when an answer is needed

All are Lazy except REDUCE

![Laziness](https://imgur.com/vgxU0QK.jpg)

REDUCE will try to iterate over the entire sequence, so you must ensure it is finite before attempting a reduction

## Decompilation

```
\  inspect the internals of a word

SEE        \ decompiles a named word
DECOMPILE  \ decompiles a given XT to screen
```

![Decompilation](https://imgur.com/F7qodUB.jpg)

## The Data Section
- Every word also has an optional data section
- List of slots, in which you can stuff various items: integers, reals, text, XTs, etc

```
,  \  list of slots is created after ,
```

## Fetch and Store
![Fetch and Store](https://imgur.com/J1f1Jhk.jpg)

# Misc

## Other key words

```
EXIT       \ exit word
BP         \ breakpoint for debugging
DECOMPILE  \ decompile any XT
```

## Other words

```
[char]     \ used to create a character

** \ takes two XTs and returns a new XT, resulting in a composition function
~ \  better way to write **

{{
}}
```

# Resources

[Conversation Design by Google Assistant](https://developers.google.com/assistant/conversation-design/welcome)

[Guidelines for Responsible Conversational AI by Microsoft AI](https://aidemos.microsoft.com/responsible-conversational-ai)

[Colour combination for chatbot UI/UX](https://color.adobe.com/create/color-contrast-analyzer)