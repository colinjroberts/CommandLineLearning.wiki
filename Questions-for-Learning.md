Questions consist of snippets of C++ code and one of two questions: "What does this do?" or "What, if anything is wrong with this code?"

## "What does this do?"
Questions in this category aim to help one learn terms, features of C++, and syntax.

### E.g.
```
1 int i = 5;
2 int* P;
3 P = &i;

1 - An integer variable called "i" is created and assigned the value 5.
2 - A pointer (to an int) called "P" is created, but does not point at anything yet.
3 - The pointer P is assigned a reference to int i. P now points to i.
```

## "What, if anything, is wrong with this code?"
Questions in this category aim to help one hone their code proofreading skills and their knowledge of how C++ code executes.

### E.g.

```
1 int* P;
2 *P = 5;

! - Attempting to dereference a null pointer.
1 - A pointer (to an int) called "P" is created, but does not point at anything yet.
2!- The pointer P is dereferenced in attempt to assign it the value 5. Because P does not point to anything yet, it cannot be dereferenced.
```

```
1 int* P;
2 P = new int;
3 P = nullptr;

! - Memory Leak
1 - A pointer (to an int) called "P" is created, but does not point at anything yet.
2 - Pointer P is assigned a new integer. When new is called, a pointer is returned.
3!- Pointer P is assigned the value nullptr leaving the dynamically allocated int inaccessible.
```

## Potential Topics and Ideas
* Pointers
  * Referencing and dereferencing
    * Initializing pointers with values
    * When pointers go out of scope
  * Accessing data members
  * Diff between references and pointers
   
* Dynamically allocating memory with new
  * Dynamically allocating an object and forgetting to assign to a pointer
  * Allocating an object, then repointing its only pointer
  * Pointing multiple pointers to the same object, then moving them around.

* Class vs Struct default access
  * Classes are private by default
  * Structs are public by default

* Functions and Methods
  * Trying to use ordinary functions to access private data
  * Trying to use private methods outside of a class
  * A const method modifying data members
  * A method with a const parameter attempting to modify the parameter
  * Functions return the wrong type

* Arrays
  * Remember they are pointers
  * Operations with array pointers
  * Accessing values

* Passing by Reference and Value
  * Editing a parameter passed by value thinking it was passed by reference

* Linked Lists
  * Inserting/removing nodes at the beginning or end
  * Inserting/removing nodes in the middle

* Binary Search Trees
  * Inserting/removing first/last nodes
  * Inserting/removing nodes in the middle
  * Changing the criteria for comparison

* Recursion
  * Functions that never approach the base case
  * Functions that never call themselves


## Writing Approach
My current thought is to write at least 1 questions for each type of problem with several fundamental and derived data types (bool, int, float, char, pointer, array), then see where there might be overlap across questions. A well formed question would involve a single code snippet which could have 0-5 problems in it such that different versions appear in different situations, but it has a maximum problem version. In the simplest case, all of these versions just get mixed up in the others. More advanced versions can suggest you complete the lower level ones first before moving to the harder ones.

