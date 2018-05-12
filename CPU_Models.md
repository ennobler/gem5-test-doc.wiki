  - [SimpleCPU](SimpleCPU "wikilink") - A good place to start learning
    about how to fetch, decode, execute, and complete instructions in
    M5.
  - [O3CPU](O3CPU "wikilink") - Specific documentation on how all of the
    pipeline stages work, and how to modify and create new CPU models
    based on it.
  - [Checker](Checker "wikilink") - Details how to use it in your CPU
    model.
  - [InOrderCPU](InOrder "wikilink") - Specific documentation on how all
    of the pipeline stages work, and how to modify and create new CPU
    models based on it.

## Supporting classes

  - [StaticInst](StaticInst "wikilink") - Used to hold static
    information and methods about specific binary instructions, such as
    addq's or subq's.
  - [DynInst](DynInst "wikilink") - Used to hold dynamic information
    about instructions in the pipeline, such as the PC or predicted
    target.
  - [ThreadState](ThreadState "wikilink") - Used to store thread
    information that is generic across CPU models.
  - [SimpleThread](SimpleThread "wikilink") - Used by simple CPU models
    to store architected state and provide the ThreadContext interface.

## Interfaces

  - [ThreadContext](ThreadContext "wikilink") - The ThreadContext class.
    Used to provide an interface for objects outside of the CPU to
    access the specific thread state.
  - [ExecContext](Execution_Basics#ExecContext "wikilink") - The
    ExecContext interface. An implicit interface that is used by the ISA
    in order to access the CPU's architected state.

## Miscellaneous

  - [Register Indexing](Register_Indexing "wikilink") - How the CPU
    models keep track of register indices between RISC and CISC ISAs.