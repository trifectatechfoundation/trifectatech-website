+++
title = "Custom allocators for C to Rust rewrites"
template = "proposal.html"
+++

# Custom allocators for C to Rust rewrites

*Proposal by [Trifecta Tech Foundation](https://trifectatech.org/about/). Work to be executed by [folkertdev](https://github.com/folkertdev), [Gelbpunkt](https://github.com/Gelbpunkt) and collaborators.*

Rust 1.100.0 stabilized custom allocators. However, in practice the APIs that were stabilized don't yet cover practical use cases. The goal of this project is to make progress on stabilizing the APIs we need in systems programming projects, specifically ones where a user can provide their own allocation and deallocation functions.

Work items:

- a builder API for box
- move to stabilize custom allocators on `VecDeque`
- prototype Rust custom allocator integration with LLVM
- improve standard library performance

Funding request: EUR 35.000 or ~ USD 37,500.

## A builder API for Box

The main feature that we miss is fallible allocations, of both uninitialized or zeroed values and slices.

There are unstable functions for fallible allocation, but those will not be stabilized. The issue is one of naming and API surface. There are many flavors of allocation that a user maywant. In a custom allocator or not, zeroed, uninit, a single value or a slice. In the future emplacement (guaranteeing the allocated value does not go via the stack) may add another axis. So, we need to look for alternative designs.

For `Vec`, which has many methods that allocate, reallocate or free, the current plan is to add [`fallible::FallibleVec`](https://github.com/rust-lang/rust/pull/157394). It has the same API as `Vec`, but functions that touch the allocator return a `Result`, e.g. `fn push(&mut self, value: T) -> Result<(), AllocError>`. The implementation here is already basically done. 

For `Box` there is an idea of using a builder pattern for construction. While `fallible::FallibleBox` can also be explored, `Box` only allocates on construction, so duplicating the full API makes less sense. The issue at <https://github.com/rust-lang/wg-allocators/issues/90> has some additional context, there is a PoC implementation at <https://play.rust-lang.org/?version=nightly&mode=debug&edition=2021&gist=1e4ee1bb361af4f6b0807ccc4313508b>.

The questions that we aim to answer are:

- Does it spark joy?
- Is the codegen going to be good?
- Can this be shared with `Rc` and `Arc`?

## Add custom allocator support to `VecDeque`

In `libzstd-rs-sys` we make use of multi-threading, and a `VecDeque` (used as a queue) with custom allocators would help simplify a piece of code that is currently quite hairy.

We will put up the stabilization PR and write a stabilization report.

## Prototype `NativeAllocator`

The `Global` allocator makes use of LLVM attributes to optimize allocations, and LLVM special-cases use of `malloc` and `free`. But for a truly custom allocator where a user passes in two function pointers, LLVM doesn't currently understand that they represent an allocator.

`NativeAllocator` is the placeholder name for an allocator which would opt into allowing these kinds of optimizations.

```rust
// allocate and deallocate are just trait methods; LLVM can't just elide them
pub fn foo<A: Allocator>(x: u32, alloc: A) -> u32 {
    let b = Box::new_in(x, alloc);
    *b + 1
}

// the contract of NativeAllocator is that allocations can be elided  
pub fn foo<A: Allocator>(x: u32, alloc: NativeAllocator<A>) -> u32 {
    let b = Box::new_in(x, alloc);
    *b + 1
}
```

We will prototype an implementation and identify remaining blockers in LLVM.

## Improve standard library performance

Rust matching C performance is crucial for the success of our projects. We regularly find inefficiencies in the standard library, the compiler, and LLVM. We want to (continue to) fix these issues.

In the vein of these recent `rust-lang/rust` PRs:

- [optimize `Layout::repeat_packed`](https://github.com/rust-lang/rust/pull/1668960)
- [optimize `ArrayWindows::nth`](https://github.com/rust-lang/rust/pull/166663)
- [add `Zip::nth` fast path](https://github.com/rust-lang/rust/pull/166598)

And these `llvm` PRs:

- [combine unsigned compare of disjoint or](https://github.com/llvm/llvm-project/pull/248196)
- [Only demand the low 8 bits of the BZHI index](https://github.com/llvm/llvm-project/pull/245235)