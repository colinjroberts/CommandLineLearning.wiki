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
2 - The pointer P is dereferenced in attempt to assign it the value 5. Because P does not point to anything yet, it cannot be dereferenced.
```

```
1 int* P;
2 P = new int;
3 P = nullptr;

! - Memory Leak
1 - A pointer (to an int) called "P" is created, but does not point at anything yet.
2 - Pointer P is assigned a new integer. When new is called, a pointer is returned.
3 - Pointer P is assigned the value nullptr leaving the dynamically allocated int inaccessible.
```

## Potential Topics
* Pointers
  * Referencing and dereferencing
    * Initializing pointers with values
    * When pointers go out of scope
  * Accessing data members
   
* Dynamically allocating memory with new
  * Creating and forgetting to assign to a pointer
  * 

* Class vs Struct default access

* Arrays
  * Accessing values