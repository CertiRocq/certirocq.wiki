# Generated glue code

When the `CertiCoq Compile` vernacular command is run, as described in [[the plugin page|The CertiCoq Plugin]], CertiCoq creates `glue.filename.c` and `glue.filename.h` files among other things. These two files do not contain the compiled program, but glue code functions in C that the programmer can use when writing foreign functions. For each of the Coq types used in the compiled definitions, 5 kinds of things are generated:

**1. `struct` definitions to represent the arguments to each constructor in the type.**

For the `list` type in Coq, you would have:
```c
struct Coq_Init_Datatypes_nil_args {
};

struct Coq_Init_Datatypes_cons_args {
  unsigned long long Coq_Init_Datatypes_cons_arg_0;
  unsigned long long Coq_Init_Datatypes_cons_arg_1;
};
```

The `nil` constructor takes no constructor so its `struct` is empty. This is redundant; it exists for the sake of convention.

The `cons` constructor takes 2 arguments, one for the head, and one for the tail. Notice how the `list` type has a type parameter which normally would be included as an argument in the full type `@cons : forall A : Type, A -> list A -> list A`. But since CertiCoq does not represent parameters of a type in runtime, the `struct` for `cons` only has 2 fields.

The `unsigned long long` C type in here is the uniform value type for 64-bit mode of CertiCoq. CertiCoq currently cannot generate code with C `typedef`s, so the generated code has `unsigned long long` instead of a type alias like `value`, which is defined in `values.h` so the programmer can use it in their main C file.

These `struct`s reflect how CertiCoq represents Coq values in C, just without the header. [[You can read more about the value representation here.|Memory Model and Garbage Collection]]

**2. C functions to construct Coq values.** For the `list` type, you would have:

```c
unsigned long long make_Coq_Init_Datatypes_list_nil(void)
{
  return 1;
}

unsigned long long make_Coq_Init_Datatypes_list_cons(unsigned long long arg0, unsigned long long arg1, unsigned long long *argv)
{
  // elided
}

unsigned long long alloc_make_Coq_Init_Datatypes_list_cons(struct thread_info *tinfo, unsigned long long arg0, unsigned long long arg1)
{
  // elided
}
```

The `nil` constructor takes no arguments, so it is represented as an integer in runtime.

The `cons` constructor is represented as a pointer to a part of memory that holds the arguments. When creating new Coq values in C, the programmer can decide whether to put this information in the memory controlled by the CertiCoq garbage collector. We call this area the CertiCoq heap. Or the programmer can decide to manually allocate some memory for the arguments of the constructor. We will call this the C heap.

* The `make_Coq_Init_Datatypes_list_cons` function is for creating Coq values on the C heap. The last argument `argv` needs to have available memory for this function to write on, one word for each constructor. It also need a word right before where the pointer points to, to store header information. For mutable structures, we recommend allocating on the C heap, but the programmer is responsible for freeing this memory later or keeping track of what can be freed when. The CertiCoq garbage collector will not touch this piece of memory.
* The `alloc_make_Coq_Init_Datatypes_list_cons` function is for creating Coq values on the CertiCoq heap. It takes a `tinfo` argument, which contains information about the CertiCoq runtime. At the call site, the programmer must have this runtime argument to be able to allocate on the CertiCoq heap. We recommend this function for Coq values that will be treated purely.

**3. A function to get which constructor a Coq value representation belongs to.** (the tag of the constructor) For the `list` type, this would be:

```c
unsigned int get_Coq_Init_Datatypes_list_tag(unsigned long long v)
{
  // elided
}
```

A tag is an index (starting from 0) denoting the order of the constructor that was used to create the value at hand.
When the C representation of a Coq value is passed into this function, it returns `0` for `nil` and `1` for `cons`. For further ease of use the programmer can define `typedef enum { NIL, CONS } coq_list;` and treat the result of this function to be of type `coq_list`, but CertiCoq does not generate this yet.

For a type `Inductive T := A | B | C | D.`, `A` would have the tag 0, `B` would have 1, `C` would have 2, and `D` would have 3, regardless of what arguments the constructors of `T` take. There is also a concept of constructor ordinals in the compiler, which is counting boxed and unboxed constructor separately, starting from 0, but that should not be confused with tags. We advise FFI users not to use ordinals.

**4. Functions to extract arguments from a Coq value representation.** For the `list` type, this would be:

```c
struct Coq_Init_Datatypes_nil_args *get_Coq_Init_Datatypes_nil_args(unsigned long long v)
{
  return (struct Coq_Init_Datatypes_nil_args *) 0;
}

struct Coq_Init_Datatypes_cons_args *get_Coq_Init_Datatypes_cons_args(unsigned long long v)
{
  return (struct Coq_Init_Datatypes_cons_args *) v;
}
```

Notice how for the `nil` constructor you always get a null pointer (redundant but there for convention), but for the `cons` constructor you get a pointer to a `struct` we described earlier in this document.

**5. C functions to print Coq value representations as S-expressions.** For the `list` type, this would be:

```c
void print_Coq_Init_Datatypes_list(unsigned long long v, void print_param_A(unsigned long long))
{
  unsigned int tag;
  void *args;
  tag = (get_Coq_Init_Datatypes_list_tag)(v);
  switch (tag) {
    case 0:
      (printf)(*(names_of_Coq_Init_Datatypes_list + tag));
      break;
    case 1:
      args = (get_Coq_Init_Datatypes_cons_args)(v);
      (printf)(lparen_lit);
      (printf)(*(names_of_Coq_Init_Datatypes_list + tag));
      (printf)(space_lit);
      (print_param_A)(*((unsigned long long *) args + 0));
      (printf)(space_lit);
      (print_Coq_Init_Datatypes_list
        )(*((unsigned long long *) args + 1), print_param_A);
      (printf)(rparen_lit);
      break;
    
  }
}
```

Notice how since `list` is a parameterized type, the printing functions take a function pointer to deal with values of the parameter type.

***

The glue code generator also includes certain string literals and helper functions used in the generation of these 5 kinds of things.

Finally, the generated glue code also contains 
```c
unsigned long long call(struct thread_info *tinfo, unsigned long long clo, unsigned long long arg)
```
a way to call Coq closures inside C. If the programmer compiles a function definition with CertiCoq, they can use `call` with the compiled expression to call the compiled function with a certain Coq value representation in C, which they can also create with the glue functions here.

# Examples

...