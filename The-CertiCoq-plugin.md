The CertiCoq plugin provides commands to compile Gallina programs to [Clight](https://compcert.org/doc/html/compcert.cfrontend.Clight.html), to register external functions realized in C, and to compile and run the generated C code. It uses the extracted sources of CertiCoq to OCaml.

The CertiCoq plugin can be loaded with: 
 
```coq
From CertiCoq.Plugin Require Import CertiCoq.
```

For usage information type:  

```coq
CertiCoq -help.
```

# Compiling Gallina to C

```coq
CertiCoq Compile <options> <definition>.
```

This command (recursively) compiles a Gallina definition to a C program. The relevant environment dependencies are compiled as well. The command will generate two files: `filename.c` and `filename.h`:  The generated C code and the corresponding header file. 

By default, the filename will be the fully qualified name of the definition to be compiled.

The command options are: 

* `-file "filename"`: Specifies the filename of the generated C files.

* `-ext "suff"`: Specifies a suffix to be appended to the filename.  

* `-cps`: Compiles the program to continuation-passing style. The default is direct-style compilation. Note that CPS is generally less efficient and it will result in around 2x overhead.

* `-time`: Prints timing info for each compilation phase. 

* `-O N`, where N=0 or N=1: N=1 (default) will enable the λΑΝF transformation lambda-lifting that will try to allocate closure environments is registers. N=0 disables lambda lifting. 

* `-time_anf`: print timing info for each phase of the λANF pipeline.

* `-args N` : Maximum number of (user) arguments in the generated C code. The default is N=5. The rest of the arguments are passed using a global array.

Note that compiling code that contains computationally relevant axioms will fail, unless user specifies C functions that realize the axiom. (next section).

# Extracting constants to C functions

CertiCoq supports mapping Gallina constants (including axioms) to specific C functions.

```coq
CertiCoq Compile <options> <definitions>
  Extract Constants [ constant1 => "c_function1",
                      ... , 
                      constantN => "c_functionN" ]
  Include [ "file1.h", ... , "fileM.h" ].
```

The above command will map specify which Gallina constants are compiled to which functions and the files that contain the function declarations (that will be included in the generated C code). 

An N-ary Gallina function should be implemented with an N-ary C function. Note that in Gallina the constant is still a first-class function that can be handled as an ordinary function (e.g., partial application).  

A 0-ary Gallina definition should be implemented with a 0-ary C function.

Note that functions implemented in C cannot (currently) allocate data on the CertiCoq heap. They can only manipulate Gallina data structures that are allocated by the compiled program.

The arguments and the results of the C functions must fit into machine integers (default 64 bits). Opaque datatypes realized in C must be either pointers _outside_ the Certicoq heap or have an 64bit unboxed representation with the least significant bit set to 1 (for compatibility with CertiCoq's garbage collector).  

For modular registration of extracted constants, use the `CertiCoq Register` command:

```coq
CertiCoq Register 
  [ constant1 => "c_function1", 
    ... , 
    constantN => "c_functionN" ]
  Include [ "file1.h", ... , "fileM.h" ].
```

The effects of `CertiCoq Register` commands can be accumulated to register FFI functions, and is taken into account in subsequent calls to the  `CertiCoq Compile` commands.

If you are writing foreign functions in C, you will want to generate glue code. The command that generates glue code is `CertiCoq Generate Glue`:

```coq
CertiCoq Generate Glue -file "glue" [ bool, nat, option ].
```

The code generated through this command is described in more detail in a [[separate page|Glue Code and FFI]].

# Default FFI implementations

When loading `CertiCoq.CertiCoq`, one gets FFI implementations for primitive integer (`CertiCoq.PrimInt63`) and floating point (`CertiCoq.PrimFloats`) operations along with an interface for calling Coq back `CertiCoq.CoqMsgFFI`. This module provides the following functions that are realized by calling back Coq:

```coq
Axiom (coq_msg_info : string -> unit).
Axiom (coq_msg_notice : string -> unit).
Axiom (coq_msg_debug : string -> unit).
Axiom (coq_user_error : string -> unit).
```

# Compiling the generated C code

Once the C files are generated they can be compiled with an ordinary C compiler (like GCC or Clang) or the CompCert verified compiler. The generated C files must be linked with the garbage collector. 

This is currently done manually:   (TODO: better way of doing this?)
* The files `gc_stack.c` (or `gc.c` if -cps is used), gc.h, values.h must be in the same directory as the generated C code. These files are in `theories/runtime` and must be copied manually. 

The recommended compilation command is: 

```
gcc -o <file> -Wno-everything -O2 -fomit-frame-pointer -I certicoq/plugin/runtime gc_stack.c filename.c glue.c <other_files>
```

where `filename.c` is the generated C code, `glue.c` is the generated glue code, and `gc_stack.c` is the garbage collector implementation.

Make sure that the `certicoq` part of the `-I certicoq/plugin/runtime` option points to your CertiCoq repository clone. If you are installing with the OPAM command, you can also point to `~/.opam/4.13.1+flambda/.opam-switch/build/coq-certicoq.dev+8.17/plugin/runtime`. (though the folder names depending on the OCaml or CertiCoq version may be different on your machine.)

# Compiling and running programs

The `CertiCoq Run` command provides an all-in-one command that produces C files, compiles them with `gcc` (preferably) or `clang` and runs them, redirecting the standard output in the `info` buffer of Coq and standard error in the error output of Coq. 

# Printing λANF 

The CertiCoq plugin allows to emit λANF, the core intermediate representation of CertiCoq. 

```coq
CertiCoq Show IR <options> <definition>.

CertiCoq Show IR <options> <definition> 
  Extract Constants [ constant1 => "c_function1", 
                      ... , 
                      constantN => "c_functionN" ].
```

Note that the program is printed after compilation through the λANF pipeline, and it is closure-converted and hoisted (i.e., all functions are defined at the top-level, just as a C program). 
