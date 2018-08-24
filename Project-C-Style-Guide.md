# Inspiration

The inspiration for this document is derived from the publicly available project style guide for C++ Google Projects, from the the publicly available style guide for the Linux Kernel, and my own personal experience as an Engineer at Cisco. Though I would say most of this document is sourced from the Google style guide as I agree with a lot of what is in the document and I feel this project has similar needs to that of googles multi-platform projects. In fact if you need further guidance, check it out @ https://google.github.io/styleguide/cppguide.html

# Background

C will be the first main development language used by this project. C has been around so long that each developer has their own way to do things. The goal of this guide is to consolidate the style used in this project, so that code can remain consistent throughout. Now if something needs to be changed, create an issue and we can talk.

The goal of this guide is to outline a list of dos and don'ts of writing code in this repository. The goal is to not limit the use of certain features, but to keep up the maintainability of this code. Though by the very nature of having a strict guide will result in some features being cut.

If something is not conforming to this style guide, either this guide needs to change or the piece of code needs to change, in anycase create an issue and we can evaluate further.

# Goals

#### Optimize for the Reader

The goal is for code to be very easily understood by clients of this library, not necessarily ease of use for the writer. Consider this, you've written a very clever line of code, by its very nature it will be code that is more difficult to decipher.


#### Be Consistent

Be Consistent with this style guide. If the style needs to be re-evaluated, fine, but that also means the codebase needs to be updated to adhere to it. At the same time, there would need to be a serious need to make the change - it can't be on a whim. It's more important to pick something and stick to it.

#### Consistency With the Community

This is not incredibly important. The goal of this project is to be a fully enclosed solution. Though from time to time we may need to rely on outside libraries. In this case, we should stick to the style guide present in these files to allow future merges to be painless.

#### Avoid Tricky Constructs

This is probably a corollary to "Optimize for the Reader" , but if we you have a choice between writing something complex, quickly, and difficult to understand over something that is simpler, more verbose, slow, but more easy to understand: choose the latter. There is an exception for every rule, but there is a high bar for them.

# Language Versions

#### C Version

At this moment we are targeting C11 or ISO/IEC 9899:2011. Which means that we are also targeting C17/C18 or ISO/IEC 9899:2018 as that is mostly a bugfix release. This means on Windows we are not supporting MSVC as a compiler.

While we are targeting C, please ensure compatibility with C++, where possible. It may come in handy in the future.

# Compatibility with C++

Where possible attempt to remain compatible with C++ constructs, so that this library can be linked against C++ projects. For more details check out this wiki entry: https://github.com/anyos/libNEOS/wiki/C-%E2%88%95-CPP-Compatibility-Guide

# Header Files

Every .c file should have a corresponding header file. The only exceptions would be some example or test code with just a main function.

# Self-contained Headers

All headers should be self-contained and able to be compiled on their own and have an h file extension. The only exception to this rule is a private implementation detail of a particular API.

# The #define Guard

All header files should have #define guards to prevent a header from being included multiple times. Additionally to prevent overlap they must include the project prefix + full file path. For example the file include/neos_nerrno.h might have the following guard:

```
 #ifndef __NEOS_INCLUDE_NERRNO_H__
 #define __NEOS_INCLUDE_NERRNO_H__
 #endif
```

# No Forward Declarations

Include the headers you need instead, the speedup is nice, but future maintainability of the file is compromised. The other side of the coin, opaque pointers may be ocassionally necessary as part of the implementation detail of an api. If this is the case, make sure to define it in a private header file with  a filename such as neos_cerrno_priv.h .  You should have a darn good reason for using opaque pointers though, such as in C where it is the only mechanism for implementing abstract data types. 
