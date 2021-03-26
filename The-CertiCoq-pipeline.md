This page explains briefly the CertiCoq pipeline and its verification status. 

1. **Reification** ( -> PCUIC)  
We reify a Gallina program to its Gallina AST using [MetaCoq](https://github.com/MetaCoq)'s reification facility.

2. **Erasure** (PCUIC -> λbox)  
We erase types and proofs using [MetaCoq](https://github.com/MetaCoq)'s verified erasure.

3. **λbox -> L2**  
L2 is a slight variation of λbox.  
Status: Proof pending

4. **Fully-applied constructors** (L2 -> L3)  
Eta expands constructor applications so that constructors are fully applied and removes type parameters.  
Status: Proof pending

5. **Eta-expand branches** (L3 -> L3)  
Ensures that expressions in the arms of pattern-matching construct are lambdas.  
Status: Verified

6. **Let-bind environment** (L3 -> L4)  
Let-binds the environment of at the beginning of the program.  
Status: Verified

7. **ANF translation** (L4 -> λΑΝF)  
Converts L4 to λANF, the core intermediate representation of CertiCoq. By default we use direct-style translation, but  
Status of CPS translation: Verified  
Status of direct translation: Proof underway

8. **ANF pipeline** (λΑΝF -> λΑΝF^C)  
The λΑΝF pipeline consists on 13 passes built from of 7 distinct transformations:  
**Inlining, Shrinking, Uncurrying, Lambda lifting, Closure conversion, Hoisting, Dead parameter elimination**  
The code is compiled to λΑΝF^C, a subset of the ANF language that has no nested functions and as such it has flat-scoping and no closures (closures are explicitly introduced by means of closure conversion).  
Status: Verified  
Each of the phases are verified. The λΑΝF comes with an _end-to-end_ compositional compiler correctness theorem. ([Top-level theorems](https://github.com/PrincetonUniversity/certicoq/blob/master/theories/L6_PCPS/toplevel_theorems.v)).  
The implementation and proof is documented in Zoe Paraskevopoulou's [thesis](http://zoep.github.io/thesis_final.pdf).


9. **C-code generation**  (λΑΝF^C -> Clight)  
Compiles λΑΝF^C to C-code.  Currently there are two code-generation procedures:  
- The old code generator, that can only handle CPS code. This phase is documented in Olivier Savary Bélanger's [thesis](https://dataspace.princeton.edu/handle/88435/dsp01zw12z817f)  
  Status: Proof underway
- The new code generator, that handles the full fragment of λΑΝF^C.    
  Status: Proof underway

