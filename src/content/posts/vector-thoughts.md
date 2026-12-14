---
title: "A Vector of Thoughts 🚂"
date: 2026-12-11
---

# A Vector of Thoughts 🚂

Vectors are **first class types** in [LLVM](https://llvm.org/docs/LangRef.html#t-vector), meaning that well... they are important. 
In general, vector instructions are very useful for performance, as they allow programmers to aggregate and pipeline operations: the core idea is to chain and parallelise computational units to perform operations simultaneously.

Interestingly, most of the issues and bugs reported in LLVM's backend have to do with vectors and their semantics. 
Moreover, different architectures deal with vector instructions differently, which obviously complicates the backend's job and shrinks the amount of code we can *reduce, reuse, recycle* ☹️. 

### Fixed-width vs. scalable vectors

- A fixed-width type such as ```ll <4 x i32>``` has a statically known number of elements
- A scalable type such as ```ll <vscale x 4 x i32>``` has `vscale` times that many elements, where `vscale` is a positive integer unknown at compile time and more specifically a power of `2`

One interesting thing is that this distinction already exists in LLVM IR, i.e., in the middle-end of the compiler. 
I was expecting it to be something only the backend needs to take care of! 
However, scalability affects the semantics of programs and if we want to reason (or better prove) the correctness of compilation, well, we gotta have some semantics to compare at both levels 🫠. 
And more in general, this whole `vscale` situation is handled in different ways, depending on the target architecture (in AArch64 `vscale = VL_bytes / 16`, in RISCV `vscale = VLENB / 8`...). 
So if we want to apply any usual transformation or canonicalisation we either insert a middle-ground, common to all architectures, that makes this possible *or* we replicate and specialise all the infrastructure for all the architectures.  
I guess that's how we learn the LLVM lesson.

### Vectors in LLVM's RISC-V backend

The RISC-V backend maps both fixed-width and scalable vector instructions to the RISC-V RVV extension (if available) or splits the vector.
RVV is based on Arm's [SVE](https://support.arm.com/architectures/scalable-vector-extensions) extension.

### Vectorisation 

Vectorisation is an optimisation that, given some input code, tries to group its operations, aiming to replace a bunch of scalar instructions with *less* vector instructions. 
So if we give a scalar code as input to the vectoriser, we'll get an output code which most likely contains a bunch of vector instructions too (and hopefully less scalar ones). 
LLVM has two vectorizers
- The [loop vectorizer](https://llvm.org/docs/Vectorizers.html#the-loop-vectorizer) transforms sequential loop iterations into vector operations, performing the same operation simultaneously on multiple elements of a vector.
- The [SLP vectorizer](https://llvm.org/docs/Vectorizers.html#the-slp-vectorizer) (superword-level parallelism) replaces scalar operations with vector ones to enable simultaneous execution independently of loops.

For example:
```cpp
int* fun(int *C){
for (int i = 0; i < 16; i++)
C[i] = C[i] + 1;
return C;
}
```

transformed with the loop vectorizer (`clang -O3 -march=rv64gcv -mabi=lp64d -fno-unroll-loops -emit-llvm`) becomes:

```ll
define dso_local noundef ptr @fun(ptr nofree noundef returned
captures(ret: address, provenance) %0) local_unnamed_addr #0 !dbg !18 {
br label %2, !dbg !30
2:
%3 = phi i64 [ 0, %1 ], [ %10, %2 ], !dbg !31
%4 = phi i64 [ 16, %1 ], [ %11, %2 ]
%5 = tail call i32 @llvm.experimental.get.vector.length.i64(i64 %4, i32 4, i1 true)
%6 = getelementptr inbounds nuw [4 x i8], ptr %0, i64 %3, !dbg !33
%7 = tail call <vscale x 4 x i32> @llvm.vp.load.nxv4i32.p0
(ptr align 4 %6, <vscale x 4 x i1> splat (i1 true), i32 %5), !dbg !33
%8 = add nsw <vscale x 4 x i32> %7, splat (i32 1), !dbg !35
tail call void @llvm.vp.store.nxv4i32.p0
(<vscale x 4 x i32> %8, ptr align 4 %6, <vscale x 4 x i1> splat (i1 true), i32 %5), !dbg !36
%9 = zext i32 %5 to i64, !dbg !31
%10 = add nuw i64 %3, %9, !dbg !31
%11 = sub nuw i64 %4, %9
%12 = icmp eq i64 %11, 0
br i1 %12, label %13, label %2, !dbg !37
13:
ret ptr %0, !dbg !43
}
```

which introduces scalable vectors ```ll add nsw <vscale x 4 x i32>```.

Instead, if we use the SLP vectorizer: 
```ll
define dso_local noundef ptr @fun(ptr nofree noundef returned
captures(ret: address, provenance) %0) local_unnamed_addr #0 !dbg !18 {
%2 = load <8 x i32>, ptr %0, align 4, !dbg !30
%3 = add nsw <8 x i32> %2, splat (i32 1), !dbg !33
store <8 x i32> %3, ptr %0, align 4, !dbg !34
%4 = getelementptr inbounds nuw i8, ptr %0, i64 32, !dbg !30
%5 = load <8 x i32>, ptr %4, align 4, !dbg !30
%6 = add nsw <8 x i32> %5, splat (i32 1), !dbg !35
store <8 x i32> %6, ptr %4, align 4, !dbg !36
ret ptr %0, !dbg !37
}
```

where vector types have fixed length.

### Formally Reasoning about Vectors 

There is not a lot support for vectors in LLVM formal reasoning tools, especially scalable ones ☹️. 
Alive2 - LLVM's main verification effort - only supports reasoning about fixed-width vectors. 
The main challenge with scalable vectors in verification settings is *keeping the scaling factor symbolic.*

### Random Thoughts

It seems to me like the challenge for LLVM is balancing *modularity* (which is usually great when we design a compiler: we don't want to spend ages thinking about all the specific patterns we might want for every arch) against *performance* (we still want to squeeze the speed out of our code for every arch and thus have specialized rewrites). 
As far as I can tell, [recent efforts](https://discourse.llvm.org/t/rfc-remove-trivial-vp-intrinsics/90972) in LLVM are trying to let the vector and scalar infrastructures mingle more!

Manipulating vectors in a compiler means having transformations that operate on two dimensions, unlikely the one-dimensional scalar ones, which is comprehensibly harder - and, I suppose, makes formal reasoning about them  challenging, cool, and useful 😛