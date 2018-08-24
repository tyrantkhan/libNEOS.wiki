# Source

This is sourced straight out of wiki as I myself do not have enough experience on the topic. As I run into issues I may expand this wiki page, check out the original here: https://en.wikipedia.org/wiki/Compatibility_of_C_and_C%2B%2B

# Constructs valid in C but not in C++ or Vice Versa

#### Always Cast Void Pointers Explicitly

Usually in C it is perfectly normal to have the following line:

```c
int *n = malloc(sizeof(int));
```

Meanwhile this would result in a invalid conversion error in C++, you would need to explicitly cast the result:

```c++
int *n = (int *) malloc(sizeof(int));
```

Just be cognizant of the fact that if you do not include stdlib.h you can run into a difficult to find bug. But you should be using the libNEOS equivalent of malloc , neos_named_malloc() anyways, so you shouldn't run into this issue regardless.


#### Pointer Assignments That Discard a const Qualifier

When you discard a const qualifier implicitly, this results in a warning in C and an error in C++. Lets avoid all that and explicitly do so.

This code would result in a warning / error in C/C++:

```C
  const int n_val = 4;
  int* n = &n_val;
``` 

Like in the case with void pointers, we will explicitly cast instead to denote our goal explicitly, like so.

```C
  const int n_val = 4;
  int* n = (int *) &n_val;
```

#### C++ overloaded functions

C++ overloaded some functions like strchr with const type qualifiers. It is preferred to use const in this situation. One example of this is strchr(). C++ has overloaded this function to accept a const and non-const string. Since this funtion does not augment the supplied string, it is preferable to supply it with a const char pointer, like so:

```C
 const char *str2 = "string Literal";
 strchr(str2, 's');
```

#### Enum Casting

Enums are of type int in C, but that is not true in C++, they are distinct types. Generally you should avoid storing them an int, I can't even think of a good reason, so avoid it! Ultimately, code would still compile since C-style enums are unscoped in C++ and thus do not require explicit or static_cast(), but for consistency's sake, stray from it.

#### Initializing const

You do not need do initialize a const variable in C, but in C++ you do!

```C
const int x;
```
will result in an error in C++, whereas the following will not!

```C
const int x = 1;
```

#### goto or switch Crossing an Initialization

C++ prohibits goto & switch from jumping past variable initializations, so do not do this whatsoever. As an aside, goto should be avoided altogether. The following would result in an error in C++ , but not in C:

```C

void foo(void)
{
    goto bar;
    int i = 1;
    bar:
        ;
}
```

#### longjmp()

While syntactically valid, a longjmp() results in undefined behaviour in C++ if the jumped-over stack frames include objects with nontrivial destructors[12]. The C++ implementation is free to define the behaviour such that destructors would be called. However, this would preclude some uses of longjmp() which would otherwise be valid, such as implementation of threads or coroutines by longjmping between separate call stacks - when jumping from the lower to the upper call stack in global address space, destructors would be called for every object in the lower call stack. No such issue exists in C.

It may be best to avoid its use in this project, but if it is used, you need to be very careful about the undefined behavior.

#### Type Shorthand

When you create a new struct, enum,  or union,  you must precede any declaration with those keywords , like in this example for the enum BOOL:

```C
  enum BOOL {FALSE, TRUE};
  enum BOOL f = TRUE;
```

In C++ the above code would work, but C++ also does an implict call to typedef such that the following shorthand works too:

```C
  BOOL {FALSE, TRUE};
  BOOL f = TRUE;
```

It is easy to achieve this effect in C as well, and you should generally define all structs , enums, and unions like so:

```C
  typedef enum {FALSE, TRUE} BOOL;
  BOOL f = TRUE
```

There is one small caveat: while enum BOOL f, will continue to work in C++, this would result in a compile error in C, so once you do the typedef, stick to the shorthand. 

#### Implicit and K&R function declarations

The former has been disallowed since 99 and the latter has been deprecated since 90. Neither work in C++. Avoid both.

Example of Implicit Function Declaration, note how foo is not declared anywhere:

```C
#include <stdio.h>

int main(void) {
  foo(void);
  return 0;
}
```

Example of K&R syntax
```C
int foo(a, p) 
    int a; 
    char *p; 
{ 
    return 0; 
}
```

#### Empty function prototypes

The following function declaration means two different things in C & C++:

```C
int foo();
```

In C it means an unspecified number of arguments, whereas in C++ it means no arguments. So the following code would compile in C, but not in C++. Note that this does not mean that there is a variable number of arguments akin to variadic, just that it is unspecified.

```C
int foo();
foo(1);
```

Instead the correct way to declare a function that takes no arguments in C (which is also valid in C++) is to do the following

```C
int foo(void);
```

#### Nested Structs

Since C++ and C scope nested structs differently, instead simply define the "inner" struct first, and then reference it within the "outer" struct, like so:

```C
typedef struct
{
    int day,
        month,
        year;
} Date;


typedef struct
{
    Date manuDate,
         purDate;
    double purPrice;
} Car;
```

#### C features incompatible with C++ which should be avoided

* <complex.h> is binary compatible since C++11, but will require the use of _Complex instead of the convenience complex keyword. I can't imagine this would ever come up in this project though.
* Variable length arrays
* The last member of a C99 structure type with more than one member may be a "flexible array member", which takes the syntactic form of an array with unspecified length. This serves a purpose similar to variable-length arrays, but VLAs cannot appear in type definitions, and unlike VLAs, flexible array members have no defined size. ISO C++ has no such feature. Example of this below:
```C
typedef struct
{
    int n, m;
    char bytes[];
} X;
```
* Array parameter qualifiers in functions, like so:
```C
int foo(int a[const]);     // equivalent to int *const a 
int bar(char s[static 5]); // annotates that s is at least 5 chars long
```
* Designated initializers for structs and arrays are valid only in C, although they are planned for addition in C++2x:
```C
typedef struct
{
    int n, m;
} X;
struct X a = {.n = 4, .m = 6};
char s[20] = {[0] = 'a', [8]='g'};
```
* C allows struct, union, and enum types to be declared in function prototypes, whereas C++ does not.

* Avoid reserved words in C++, an example of the wrong thing to do:
```C
struct template 
{
    int new;
    struct template* class;
};
```

# Constructs that behave differently in C and C++

* Character literals such as 'a' are of type int in C and of type char in C++, which means that sizeof 'a' will generally give different results in the two languages: in C++, it will be 1, while in C it will be sizeof(int). As another consequence of this type difference, in C, 'a' will always be a signed expression, regardless of whether or not char is a signed or unsigned type, whereas for C++ this is compiler implementation specific.
* C++ assigns internal linkage to namespace-scoped const variables unless they are explicitly declared extern, unlike C in which extern is the default for all file-scoped entities.
* C distinguishes two kinds of definitions of inline functions: ordinary external definitions (where extern is explicitly used) and inline definitions. C++, on the other hand, provides only inline definitions for inline functions. In C, an inline definition is similar to an internal (i.e. static) one, in that it can coexist in the same program with one external definition and any number of internal and inline definitions of the same function in other translation units, all of which can differ. This is a separate consideration from the linkage of the function, but not an independent one. C compilers are afforded the discretion to choose between using inline and external definitions of the same function when both are visible. C++, however, requires that if a function with external linkage is declared inline in any translation unit then it must be so declared (and therefore also defined) in every translation unit where it is used, and that all the definitions of that function be identical, following the ODR.
* Both C99 and C++ have a boolean type bool with constants true and false, but they are defined differently. In C++, bool is a built-in type and a reserved keyword. In C99, a new keyword, _Bool, is introduced as the new boolean type. The header stdbool.h provides macros bool, true and false that are defined as _Bool, 1 and 0, respectively.
