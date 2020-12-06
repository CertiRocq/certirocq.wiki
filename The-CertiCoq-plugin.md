The CertiCoq plugin provides commands to compile Gallina programs to Clight [1]. It uses the extracted sources of CertiCoq to OCaml. 

The CertiCoq plugin can be loaded with: 
 
`From CertiCoq.Plugin Require Import CertiCoq.`

For usage information type:  

`CertiCoq -help.`

# Compiling Gallina to C

`CertiCoq Compile <options> <definition>.`

This command (recursively) compiles a Gallina definition to a C program. The relevant environment dependencies are compiled as well.  
The command will generate four files: 

* filename.c and filename.h :  The generated C code and the corresponding header file. 
* glue.filename.c and glue.filename.h : Automatically generated glue code (and the corresponding header file) to construct and destruct Gallina values from C. 

By default, the filename will be the fully qualified name of the compiled definition.

The command options are: 

* -file "filename" : Specify the filename of the generated C files. 

* -ext "filename" : Specify a suffix to be appended to the filename.  

* -cps : compiles the program to continuation-passing style. The default is direct-style compilation. Note that cps is generally less efficient and it will result in around 2x overhead.

* -time : print timing info for each compilation phase. 

* -O N : Where N=0 or N=1. N=1 (default) will enable the λΑΝF transformation lambda-lifting that will try to allocate closure environments is registers. N=0 disables lambda lifting. 

* -time_anf : print timing info for each phase of the λANF pipeline.

* -args N : Maximum number of (user) arguments in the generated C code. The default is N=5. The rest of the arguments are passed using a global array. 

# Extracting constants to C functions

# Compiling the generated C code

# Printing λ_ANF 

