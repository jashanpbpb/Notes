# Syntax

- `#` in `#include <library.h>` is called Pre-processor Directive
- `<library.h>` is called a `header file`.
- `void` in `void function()` is called return type
- Functions like `printf` is called library function (as function declaration is in the library file)
- `main()` function is called by the OS by default and all executable in the program is contained within the `main` function.
- `&` is called the Address Operator.

# Variables

- Variable is the name of the memory location given by the developer where the data is stored.
- Memory has its own addresses in hexadecimal.
- `Declaration` : data_type variable_name;
- `Initializing` : variable_name = value;
- `Syntax` : must start with a alphabet or underscore, should not be space between characters of the variable.

# Data Types

- Primitive Data Types:
  - `Int`: numbers without decimal point. Takes 2 or 4 bytes of storage.
  - `Float`: floating point number contains decimal numbers as well. Takes 4 bytes of storage.
  - `Double`: Takes up 8 bytes of memory.
  - `Char`: character data type. takes 1 byte of data.
  - `void`: null
- Non - Primitive Data Types: (Not taught yet)
  - Derived
    - `Array`
    - `Function`
    - `Pointer`
  - User- Defined
    - `Type Definition`
    - `Structure`
    - `Union`
    - `Enum`

# Compiliation in C (how a C program is compiled)

1. Pre-Processor:
   - Imports header file in source file
   - Remove comments
   - `Preprocessor` directive in replaced by text in header file (whether the function is used or not).
   - Expands Macros (#define)
   - Creates file of extension `.i` from `.c`
   - File in still a source file (Human readable)

     `Note: Only the declaration of functions are imported (The pre-Processor imports the text in the header file as it.)`

     `Note: The header file only contains the function declaration not the definitions.`

     `Note: File processing by the pre-processor happen in main memory (RAM), and the file exists temporarily unless explicitly requested`

2. Compiler:
   - Checks syntax
   - Error checking and warning (In case of error the process is stopped)
   - Creates file of extension `.s` from`.i`.
   - Changes code to assembly code
   - Allocates memory defined the code.q
3. Assembler
   - Translates assembly language to machine Binary / language.
   - Creates file of extension `.o` from `.s`.
4. Linker
   - Creates executable file.
   - imports Linked Libraries (aka Library Files) in the binary file.
   - Combines `.i`, `.s`, `.o` in one file `.exe or .out`

`In Short: Files generated: (.c) --> (.i) --> (.s) --> (.o) --> .(out or .exe or .o)`

<table style="width: 100%; maxwidth: 400px;">
	<tr>
		<th></th>
		<th>Component</th>
		<th>From</th>
		<th>to</th>
		<th>Gcc flag</th>
	</tr>
	<tr>
		<td>1.</td>
		<td>Preprocessor</td>
		<td>.c</td>
		<td>.i</td>
		<td>-E</td>
	</tr>
	<tr>
		<td>2.</td>
		<td>Compiler</td>
		<td>.i</td>
		<td>.s</td>
		<td>-S</td>
	</tr>
	<tr>
		<td>3.</td>
		<td>Assembler</td>
		<td>.s</td>
		<td>.o</td>
		<td>-c</td>
	</tr>
	<tr>
		<td>4.</td>
		<td>Linker</td>
		<td>.o</td>
		<td>.exe or .out</td>
		<td>no flag needed</td>
	</tr>
</table>

# Operators in C

- Operator is a symbol which instruct out computer system to perform manipulation on data (logical or mathematical manipulation)
- Type of Operators:
  - Unary Operators `One Operand`:
    - Increment / Decrement ++/--
    - Unary +/-
    - Dereferencing \*
    - Address
    - Sizeof
    - Type
  - Binary Operators `Two Operands`:
    - Arithmetic
    - Relational
    - Logical
    - Bit-wise
    - Assignment
  - Ternary Operators `Three Operands`:
    - Conditional expression

## Arithmetic Operators:

- Addition: +
- Subtraction: -
- Multiplication: \*
- Division: /
- Modulus: % (Do not work on floating point numbers)

## Relational Operations:

- Used to compare two operands.
- Types:
  - `>` : Greater than
  - `<` : Less than
  - `==` : Is equal to
  - `>=` : Greater than or equal to
  - `<=` : Less than or equal to
  - `!=` : Not equal to

## Logical Operators

- Types:
  - `&&` : Logical And operator
  <table style="width: 400px; margin-left: 20%;">
  	 <tr>
  		 <th>X</th>
  		 <th>Y</th>
  		 <th>Output</th>
  	 </tr>
  	 <tr>
  		 <td>0</td>
  		 <td>0</td>
  		 <td>0</td>
  	 </tr>
  	 <tr>
  		 <td>1</td>
  		 <td>0</td>
  		 <td>0</td>
  	 </tr>
  	 <tr>
  		 <td>0</td>
  		 <td>1</td>
  		 <td>0</td>
  	 </tr>
  	 <tr>
  		 <td>1</td>
  		 <td>1</td>
  		 <td>1</td>
  	 </tr>
  </table>
  - `||` : Logical Or operator
  <table style="width: 400px; margin-left: 20%;">
  	 <tr>
  		 <th>X</th>
  		 <th>Y</th>
  		 <th>Output</th>
  	 </tr>
  	 <tr>
  		 <td>0</td>
  		 <td>0</td>
  		 <td>0</td>
  	 </tr>
  	 <tr>
  		 <td>1</td>
  		 <td>0</td>
  		 <td>1</td>
  	 </tr>
  	 <tr>
  		 <td>0</td>
  		 <td>1</td>
  		 <td>1</td>
  	 </tr>
  	 <tr>
  		 <td>1</td>
  		 <td>1</td>
  		 <td>1</td>
  	 </tr>
  </table>
  - `!` : Logical Not operator \* Syntax: `!X`
  <table style="width: 400px; margin-left: 20%;">
  <tr>
  <th>X</th>
  <th>Output</th>
  </tr>
  <tr>
  <td>0</td>
  <td>1</td>
  </tr>
  <tr>
  <td>1</td>
  <td>0</td>
  </tr>
  </table>

## Assignment Operators

- `=` : Simple Assignment
- `+=` : Add and Assign
- `-=` : Minus and Assign
- `*=` : Multiply and Assign
- `/=` : Divide and Assign
- `%=` : Modulus and Assign
- `<<=` : Left Shift and Assign
- `>>=` : Right Shift and Assign
- `^=` : XOR and Assign
- `|=` : OR and Assign
- `&` : AND and Assign

## Bitwise operators

- Used to perform operation at bit level
- Types:
  - `>>` : Right Shift
  - `<<` : Left Shift
  - `&` : Bitwise AND
  - `|` : Bitwise OR
  - `~` : Bitwise First Compliment
  - `^` : Bitwise XOR (Exclusive OR) (1 if both bits are same)

# Algorithm and Flowchart

## Algorithm

- An algorithm is a _finite_ set of instructions (_unambigious_) which when executed perform a particular task.
- Characteristerics
  - _finite_
  - Algorithm should produce the desired output
  - should be language independent
  - Well defined input and out
  - Definitness: output should be be same for the same input
- Advantages:
  - Easy to understand
  - Language Independent
  - Reusable
- Disadvantages:
  - No standardization rules to write am algorithm
  - No visualization of program control flow

## Flowchart

- A flowchart is a graphical representation of an algorithm or program in which each instruction is represented by a standard symbol and the flow of control is represented by arrows.

| Shape         | Meaning            |
| ------------- | ------------------ |
| Oval          | Start Stop         |
| Parallelogram | Input Output       |
| Rectangle     | Processing         |
| Diamond       | Decision Statement |
| Circle        | On page Connector  |
| Pentagon      | Off page Connector |

- Advantages:
  - Graphical representation.
  - Easy to trace flow of control.
  - Standardization
  - Easy to understand than algorithm
- Disadvantages:
  _ Time consuming
  _ Difficult to modify \* Difficult to represent complex logic
  `Note: Study about posterior`

# Conditional Statements:

- Conditional statements are used to make decision based on certain conditions. We then use those conditions to execute a particular block of statements or statement based on whether a condition is true or false.
- Types of conditional statements:
  - If
  - If - else
  - Nested If - else
  - If - else ladder
  - Switch
- After `if` statement only the next line executed based on the condition. To execute multiple lines use `{ }`.
- Nested If - Else :
  - `If - Else` statement inside `If - Else` statement
  - Disadvantage : If used frequently code becomes unreadable
  - Disadvantage : (Dangling else statement) Sometimes a programmer can get confused if nested if-else used without curly braces `{}` . It can get difficult to differentiate which else is of which if statement.

# How is data stored in memory

- Text or Int data:
  - positive:
    Number is converted into binary and stored as it is
  - negative:
    - When Storing : 2's complement
    - When checking : compiler checks `most significant bit` if `msb` is `1` it treats it as negative number otherwise as positive.
  - Decimal point number : mantissa and fraction part is stored separately
  - Multiplication:
    - `5 * 1` : 5 is multiplicant and 1 is muliplier.
    - Using `left shift`
    - Eg: 5 _ 2 ; `0101` _ `0010` = left shift by one
      what is the

# Memory Management in C

## Memory Segments Overview

### Stack

- Used for:
  - Local variables
  - Function parameters
  - Return values
  - Function call frames
- Managed automatically (LIFO - Last In First Out)

---

### Heap

- Used for dynamic memory allocation at runtime
- Manually managed (`malloc`, ,`calloc`, `new`, `free`, `delete`)
- Slower than stack but more flexible

---

### Data Segment

- Stores:
  - Static variables
  - Global variables
- Lifetime: Entire program execution
- Initialized data stored here
- Example:
  ```c
  int a = 0;
  ```

# Array:

- Used to contain contiguous data of same type. (Stored in stack by default)
- Linear data structure that stores fixed data. (arr size defined at definition)
- Syntax of arr:

```c
int arr[3] = {1,2,3};
```

`[NOTE]: total data: int takes 4 bytes and arr is of len 4 so total memmory occupied is 16bytes (int size can be different in different systems)`


| index 0 | index 1 | index 2 |
| ------- | ------- | ------- |
| 1       | 2       | 3       |

- Data is accessed using index of the arr (starts from 0).
- Array name is stored as a pointer (base address).
- Index is always positive
- Arr size can't be empty.
- Address of `arr[0]` and base address of arr is the same.
- When adding index to the base address of the arr the compiler automatically multiplies the index with the data type.

## 2D Array

- Syntax:

```c
int arr[3][9];
```

# Pointers

- Pointer variable is a variable that points to objects and variables using addresses
- Declaration: 
```c 
	int *p;
	# p can store the address of int type objects
	# this states that p is a pointer that can point to objects of int type
```
- Declaring a pointer makes space for address but doesn't actually store anything 
- To get address of any variable address operator is used i.e `&`
- To gain access to the object that the pointer points to `*` de-reference or indirection operator is used
```c
	int a, *p = &a
	# p pointer variable points to 'a' and stores address of the memory location that a occupies
```
- De-referencing or indirection of uninitialized variable causes undefined behavior  (can cause the program to crash or may result in garbage value)  called `wild pointer`.
- Directly assigning value to pointer variable is dangerous as it can cause to pointer to access out of bound memory which results in program crashing or may return garbage
- Pointer assignment: 
```c
	int a,b, *p = &a, *q;
	a = 1;
	q = p
	# *p is also equal to 1;
	# p is equal to the address of a
	# q also contains the address of a
```
```mermaid
flowchart LR
	p[p] --> a[a = 1]
	q[q] --> a[a = 1]
	b[b = ?]
```
```c
	int a = 1, b, *p = &a, *q = &b;
	
	*q = *p;	
	# means q (derefereced to b) is equal to p (dereferenced to a (a = 1))
	# so a = 1 and b = 1; (data duplicated)
```

```mermaid
flowchart LR
a[a = 1] 
b[b = ?]
p[p] --> a
c[q] --> b

g[*q i.e b] --> h[*p i.e a = 1]
i[b = 1]
```

# Recursion
- print till or equal 40 and times 2

```mermaid 
  flowchart TD 
  function(rec_function 10) --|n <= 40|--> a[[print 10]]
  function --|n <= 40|--> b[rec_function 20]
  b --|n <= 40|--> c[[print 40]]
```

- print 1 till 5 using recursion
```mermaid
  flowchart TD
  fun[function 1] --n <= 5--> a[[print 1]]
  fun --n = 1--> fun2[function 1+1]
  fun2 --n <= 5--> b[[print 2]]
  fun2 --n = 2--> fun3[function 2+1]
  fun3 --n <= 5--> c[[print 3]]
  fun3 --n = 3--> fun4[function 3+1]
  fun4 --n <= 5--> e[[print 4]]
  fun4 --n = 4--> fun5[function 4+1]
  fun5 --n <= 5--> f[[print 5]]
```
# Linux C Toolchain Overview

## High-Level Comparison

| Tool       | Compiler Frontend | Backend | libc  | Typical Target     |
| ---------- | ----------------- | ------- | ----- | ------------------ |
| gcc        | GCC               | GCC     | glibc | Most Linux distros |
| clang      | Clang             | LLVM    | glibc | Modern Linux/macOS |
| musl-gcc   | GCC               | GCC     | musl  | Static binaries    |
| musl-clang | Clang             | LLVM    | musl  | Portable binaries  |

---

# GCC + glibc

```mermaid
flowchart TD

A[hello.c]

A --> B[Preprocessor cpp]
B --> C[Compiler gcc]
C --> D[Assembly hello.s]
D --> E[Assembler as]
E --> F[Object File hello.o]

F --> G[Linker ld]

G --> H[glibc libc.so]
G --> I[libm.so]
G --> J[libpthread.so]

H --> K[Executable hello]

K --> L[Linux Loader]
L --> M[glibc runtime]
M --> N[Linux Kernel]
```

Command:

```bash
gcc hello.c -o hello
```

Produces:

```text
Dynamically Linked Executable
```

---

# GCC + glibc (Static)

```mermaid
flowchart TD

A[hello.c]

A --> B[cpp]
B --> C[gcc]
C --> D[as]
D --> E[hello.o]

E --> F[ld]

F --> G[libc.a]
F --> H[libm.a]

G --> I[Single Executable]

I --> J[Linux Kernel]
```

Command:

```bash
gcc -static hello.c -o hello
```

Produces:

```text
Large Self-Contained Binary
```

---
 # Clang + glibc

```mermaid
flowchart TD

A[hello.c]

A --> B[Clang Frontend]

B --> C[LLVM IR]

C --> D[LLVM Optimizer]

D --> E[LLVM Code Generator]

E --> F[Assembly]

F --> G[Assembler]

G --> H[Object File]

H --> I[Linker]

I --> J[glibc]
I --> K[Other Shared Libraries]

J --> L[Executable]

L --> M[Linux Loader]
M --> N[glibc Runtime]
N --> O[Linux Kernel]
```

Command:

```bash
clang hello.c -o hello
```

---

# musl-gcc

```mermaid
flowchart TD

A[hello.c]

A --> B[gcc Frontend]
B --> C[Compiler]
C --> D[Assembler]
D --> E[hello.o]

E --> F[Linker]

F --> G[musl libc]

G --> H[Executable]

H --> I[musl Dynamic Loader]
I --> J[Linux Kernel]
```

Command:

```bash
musl-gcc hello.c -o hello
```

---

# musl-gcc Static

```mermaid
flowchart TD

A[hello.c]

A --> B[gcc]
B --> C[Assembler]
C --> D[hello.o]

D --> E[Linker]

E --> F[libc.a musl]

F --> G[Standalone Executable]

G --> H[Linux Kernel]
```

Command:

```bash
musl-gcc -static hello.c -o hello
```

Common for:

- Containers
- BusyBox
- Rescue systems
- Embedded Linux

---

# musl-clang

```mermaid
flowchart TD

A[hello.c]

A --> B[Clang Frontend]

B --> C[LLVM IR]

C --> D[LLVM Optimization]

D --> E[LLVM Codegen]

E --> F[Assembly]

F --> G[Object File]

G --> H[Linker]

H --> I[musl libc]

I --> J[Executable]

J --> K[musl Loader]

K --> L[Linux Kernel]
```

Command:

```bash
musl-clang hello.c -o hello
```

or

```bash
clang --target=x86_64-linux-musl hello.c
```

---

# Dynamic Linking Runtime

```mermaid
flowchart LR

A[Executable]

A --> B[Dynamic Loader]

B --> C[libc.so]
B --> D[libm.so]
B --> E[libpthread.so]

C --> F[Kernel]
D --> F
E --> F
```

Examples:

```bash
gcc hello.c
clang hello.c
musl-gcc hello.c
musl-clang hello.c
```

---

# Static Linking Runtime

```mermaid
flowchart LR

A[Executable]

A --> B[Program Code]

A --> C[libc]

A --> D[libm]

A --> E[Other Libraries]

B --> F[Linux Kernel]
C --> F
D --> F
E --> F
```

Examples:

```bash
gcc -static hello.c
musl-gcc -static hello.c
```

---

# What Happens When printf() Executes

```mermaid
flowchart TD

A[main]

A --> B[printf]

B --> C[libc Implementation]

C --> D[write System Call]

D --> E[Linux Kernel]

E --> F[Terminal]
```

For glibc:

```text
printf
  ↓
glibc
  ↓
kernel
```

For musl:

```text
printf
  ↓
musl
  ↓
kernel
```

---

# ncurses Example

```mermaid
flowchart TD

A[main.c]

A --> B[gcc or clang]

B --> C[main.o]

C --> D[Linker]

D --> E[libncurses.a or .so]

E --> F[Executable]
```

Compile:

```bash
gcc main.c -lncurses
clang main.c -lncurses

musl-gcc main.c -lncurses
musl-clang main.c -lncurses
```

Requirement:

```text
glibc compiler → glibc ncurses

musl compiler → musl ncurses
```

---

# Decision Tree

```mermaid
flowchart TD

A[Need Linux Binary]

A --> B{Portable Single File?}

B -- Yes --> C[musl-gcc -static]

B -- No --> D{Prefer LLVM?}

D -- Yes --> E[clang]

D -- No --> F[gcc]

E --> G[glibc Shared Libraries]

F --> G

C --> H[Standalone Executable]
```

---

# Summary

| Choice | libc | Backend | Best Use |
|----------|----------|----------|----------|
| gcc | glibc | GCC | Standard Linux |
| clang | glibc | LLVM | Better tooling |
| musl-gcc | musl | GCC | Static binaries |
| musl-clang | musl | LLVM | Portable + LLVM |
| gcc -static | glibc | GCC | Rarely used |
| musl-gcc -static | musl | GCC | Most common static build |