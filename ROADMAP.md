# Roadmap

What to improve in the modules that exist, and what to build next to keep learning about
compilers and the JVM. Three tracks: the modules here, new compiler topics, and a VM grown
from [`../jvm-interpreter`](../jvm-interpreter).

## Where it stands

`codegen` is the strongest part: a hand-written class file writer with a verifier-style type
analysis, stack map frames, `invokedynamic`, dynamic constants and hidden classes. The front
ends are thin by comparison. All three go from parse tree straight to bytecode, with no
semantic analysis, no intermediate representation and no optimisation. That is where most
of the unlearned material is.

## Track 1: improve what exists

### codegen

- **Compressed frames.** `SameFrame`, `AppendFrame` and the other compact forms are defined
  in `StackMapTableAttribute.kt`, but the analyzer emits only `FullFrame`. Pick the smallest
  form by diffing each frame against the previous one.
- **A real `ClassHierarchy`.** `LenientHierarchy` meets any two classes at `Object`. An
  implementation that resolves real superclasses shows why the verifier needs class loading.
- **Opcode coverage.** Missing: `imul`/`idiv`/`irem`, bitwise and shifts, `long` and `double`
  arithmetic and loads, conversions (`i2f` and friends), `putstatic`, `arraylength`,
  `tableswitch`/`lookupswitch`, `goto_w`, `monitorenter`. Add them when a front end needs
  them.
- **Debug attributes.** `LineNumberTable`, `LocalVariableTable` and `SourceFile`, so stack
  traces from generated code point at source lines.
- **A `classfile` module.** Move the format out of `codegen` into a module of its own: the
  `classfile` and `constantpool` records, descriptor parsing, `ClassWriter` and `DosWriter`.
  Two things tie them to the rest today, both to `verification`: `verificationType` in
  `descriptor.kt`, which becomes an extension in `codegen`, and the typed pointers in
  `References.kt`, which stay in `codegen` with the pool builder. `codegen` exposes the
  module as `api`, so a front end's build does not change.
- **A reader.** In that module: parse class files back into the records (a mini `javap`),
  round-trip `codegen`'s own output, and diff it against the JDK's `java.lang.classfile` API
  as a test oracle. `methodLimits` reads through it. Track 3 is built on it.

### scheme

- **Lexical addressing.** Every variable read is a `HashMap` lookup by name up an
  environment chain. Resolve variables while compiling: free-variable analysis, closure
  conversion, and boxes only for captured variables that are `set!`. The biggest single
  lesson available in the repo.
- **Calling convention.** Every call conses its arguments into a list and `Binder` unpacks
  them again. Arity-specific entry points, and `invokedynamic` call sites with inline caches
  (`MutableCallSite`, `guardWithTest`) for global lookups.
- **Self tail calls as `goto`**, keeping the trampoline for the general case.
- **Method size.** The 64 KB method limit ends the REPL. `bf` and `math` outline oversized
  code; `scheme` does not.
- **Language gaps.** Source positions on nodes, multi-line input, `let`, `cond`, `begin`,
  strings. Add the derived forms through a desugaring pass, then `define-syntax`: the first
  tree-to-tree transformation in the repo.

### bf

- **Idiom optimisation.** Clear loops (`[-]`), multiply loops, offset folding, redundant
  guard removal. Measure with a JMH benchmark over a long-running program.

### math

- **Expression optimisation.** Constant folding, common subexpression elimination by value
  numbering, and Sethi–Ullman ordering. The last one attacks a measured limit: a
  right-leaning body declares 3744 operand slots, and evaluating the deeper operand first
  collapses that.

## Track 2: new compiler topics

1. **A statically typed language.** A small C- or Pascal-like language with `int`, `double`,
   `bool`, structs, arrays and functions. It needs symbol tables, a type checker and local
   slot allocation, none of which exist here, and it drives the missing opcodes.
2. **An IR and dataflow analysis.** Lower to three-address code over a control flow graph,
   then SSA, dominators, liveness, constant propagation and dead code elimination.
   `Analyzer` is already a forward dataflow fixpoint over a lattice; this generalises it.
3. **Watching the JIT.** `-XX:+PrintCompilation`, `-XX:+PrintInlining`, JITWatch and hsdis
   on the generated classes. `bf` and `math` are designed around the 8000-byte
   `HugeMethodLimit`; this measures that choice and the scheme calling convention.
4. **A second backend.** WebAssembly, LLVM IR or raw x86-64/AArch64 from the same IR:
   register allocation, calling conventions and memory layout, which the JVM hides.
5. **Advanced language features.** `call/cc` through a continuation-passing transform,
   hygienic macros, a numeric tower that overflows to `BigInteger` via `Math.addExact`.

## Track 3: a VM, from `jvm-interpreter`

`../jvm-interpreter` is a JVM-shaped stack machine: 49 opcodes of its own numbering over
`int`, `int[]` and a 2-D `int` array, a decoder, a verifier that infers a frame per
instruction, and an interpreter loop with a cycle budget. One method, no calls, no objects,
no class files. Its verifier is the ancestor of `codegen`'s `Analyzer`: the same work queue,
`nextPcs` and per-instruction specs.

The goal that ties the two projects together: **run the class files `codegen` writes on
your own VM.**

### One repo

The VM lives here as a `vm` module, started fresh and grown toward real class files.
`jvm-interpreter` stays where it is as an archive: its opcode numbers, its jumps by
instruction index and its three-type value model all change once the VM reads class files,
so what carries over is the design — the work-queue verifier, the result types, the cycle
budget — and not the code.

What one repo buys:

- **A test corpus.** Every `bf`, `math` and `scheme` test can run the same class on HotSpot
  and on the VM and compare the results.
- **One class file model.** The reader and the writer sit over the same records, so one
  round trip — write, read, write, compare bytes — covers both.
- **Two verifiers checking each other.** `Analyzer` writes the frames, the VM checks them.
- **The JIT step**, which emits host bytecode through `codegen`.

Where the line runs:

- **Share the format**, through the `classfile` module of Track 1: class file records, the
  constant pool, descriptor parsing, the reader.
- **Keep the semantics apart, by construction.** `vm` depends on `classfile` and not on
  `codegen`, so `stackEffect()`, `Analyzer` and the instruction classes are out of its
  reach. If the VM reused them, a mistake there would be invisible to both sides and the
  cross-check would prove nothing.
- **The VM decodes opcodes from a table of its own.** It dispatches on the opcode byte and
  never builds `codegen`'s instruction objects, and a wrong number on either side fails the
  first test that runs a class on both.
- **Dependencies run one way.** `codegen` and `vm` each depend on `classfile` and not on
  each other; a front end depends on `codegen`, and on `vm` in tests only. The JIT of step
  10 needs both, and goes in a module of its own.

The cost is in the format records: they are write-only, so each needs a read path.

### Fix first

These are worth fixing in `jvm-interpreter` before its design is carried over. They come
from reading the code; none was confirmed by running it.

- **Host exceptions escape `exec`.** `newarray2` with `w = h = 65536` overflows `w * h` to
  0, the bounds check on `i` and `j` passes, and `aaload2` throws a Java
  `ArrayIndexOutOfBoundsException`. A large `newarray` throws `OutOfMemoryError`. Neither is
  an `ExecutionException`, so neither becomes an `ExecutionFailed`. Add a memory budget
  beside the cycle budget.
- **Frames must match exactly where paths meet.** A local set on one branch only is
  refused. Port the merge rule from `Analyzer`: a local the paths disagree on becomes
  unusable.
- **`ArrayValue` and `Array2dValue` are data classes over their size alone**, so two arrays
  of equal length are `equals`, and a trace prints `ArrayValue(size=6)` with no contents.
- **Unknown opcodes decode as `nop`.** Refuse them.
- **No tests.** Write them before growing it.

### Then grow

1. **Read real class files.** The reader from Track 1: constant pool, methods, the `Code`
   attribute, real opcode numbers, branch offsets relative and in bytes.
2. **A call stack.** One frame per invocation, `invokestatic`, the return instructions.
3. **First target: a `bf` program.** The class `bf` generates needs `byte[]` and `int[]`,
   `int` arithmetic, static calls, one catch-all handler, `new` and `athrow` of an
   `IllegalStateException`, and three host calls: `InputStream.read`, `OutputStream.write`
   and `flush`. Milestone: hello world, compiled by `bf`, run on the VM.
4. **Objects.** A heap, fields, `new` and `<init>`, virtual and interface dispatch, and a
   bridge to host classes. Target: `math`, which adds `float`, `Map.get` and unboxing.
5. **Exceptions.** `athrow`, the handler table, unwinding across frames.
6. **Verification by checking.** The VM's verifier infers frames. A second one checks the
   `StackMapTable` the class declares, in one linear pass, as HotSpot does. Two independent
   implementations then test each other: `Analyzer` writes frames, the VM checks them.
7. **Speed.** The verifier proves the type and the maximum depth of the stack, and the
   interpreter still boxes every `int` in an `IntValue` and casts on every pop. Use unboxed
   slots sized by the verifier, dispatch on the opcode byte, then quicken instructions once
   their constant pool entry is resolved. Compare with HotSpot under `-Xint`.
8. **Garbage collection.** Keep the heap in an array you manage; mark-sweep, then copying.
   The verifier's frames say which slots hold references, which is what a collector needs
   to find its roots.
9. **`scheme`.** `invokedynamic`, dynamic constants, `LambdaMetafactory`, class data. The
   hardest target, last.
10. **A JIT.** Translate a hot method of the VM to host bytecode through `codegen` and load
    it as a hidden class.

## Suggested order

Scheme lexical addressing and closure conversion, then the typed language, then the IR. Each
forces the `codegen` work it needs — opcodes, line numbers, the real class hierarchy — so
those need no separate pass. Track 3 runs alongside: its first three steps depend on nothing
but the class file reader.

## Reading

- *Lisp in Small Pieces* (Queinnec) — the scheme work.
- *Crafting Interpreters* (Nystrom) and *Engineering a Compiler* (Cooper and Torczon) — the
  typed language, the IR, and the interpreter loop.
- JVMS chapters 4 to 6 — alongside any `codegen` or VM work; 4.10 for the two verifiers,
  5 for loading and resolution.
- Aleksey Shipilëv's "JVM Anatomy Quarks" — the JIT step.
- *The Garbage Collection Handbook* (Jones, Hosking, Moss) — the collector.
