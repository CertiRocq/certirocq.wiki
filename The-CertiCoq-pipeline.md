This page explains briefly the CertiCoq pipeline and its verification status. 

1. **Reification** ( -> PCUIC)  
We reify a Gallina program to its Gallina AST using [MetaCoq](https://github.com/MetaCoq)'s reification facility.

2. **Erasure** (PCUIC -> λbox)  
We erase types and proofs using [MetaCoq](https://github.com/MetaCoq)'s verified erasure.

3. **Remove Constructor Parameters** (λbox -> L2)

4. **Eta-expand branches** (L3 -> L3)

4. **Let-bind environment** (L3 -> L4)

Status: Verified

5. **ANF translation** (L4 -> λΑΝF)  
Converts L4 to λANF, the core intermediate representation of CertiCoq. By default we use direct-style translation, but 

Status: Proof underway for CPS translation. No proof for direct translation.

6. **ANF pipeline** (λΑΝF -> λΑΝF^C)  

The λΑΝF pipeline consists on 13 passes built from of 7 distinct transformations:   
Inlining, Shrinking, Uncurrying, Lambda lifting, Closure conversion, Hoisting, Dead parameter elimination

Status: Each of these phases are verified. The λΑΝF comes with an _end-to-end_ compositional compiler correctness theorem. ([Top-level theorems](https://github.com/PrincetonUniversity/certicoq/blob/master/theories/L6_PCPS/toplevel_theorems.v)).

The implementation and proof is documented in Zoe Paraskevopoulou's [thesis](http://zoep.github.io/thesis_final.pdf).


7. **C-code generation**  (λΑΝF^C -> Clight)  
Compiles λΑΝF^C to C-code.  
Currently there are two code-generation procedures:  
- The old code generator, that can only handle CPS code. (Documented in Olivier Savary Bélanger [thesis](https://dataspace.princeton.edu/handle/88435/dsp01zw12z817f))  
  Status: Proof underway
- The new code generator, that handles the full fragment of λΑΝF^C.    
  Status: Proof pending

