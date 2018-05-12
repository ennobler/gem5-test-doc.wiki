Welcome to the gem5 documentation. We've worked hard to add and organize
everything in a more reasonable format, however we still haven't got to
everything. All the documentation is a wiki, so we encourage you to add
and edit sections as you find omissions and bugs.

For an overview, we have posted slides and most importantly **video** of
a tutorial at HiPEAC Computer Systems Week. See
[Tutorials](Tutorials "wikilink").

**Old Documentation:** We have some old documentation and have been
trying to move everything to the new format, but we haven't quite
succeeded yet. If you don't find the answer you're looking for here, you
might want to check [the old
documentation](OldDocumentation "wikilink").

## Getting Started

1.  [Introduction](Introduction "wikilink") - A quick introduction to
    gem5.
2.  [Source Code](Source_Code "wikilink") - Information about the source
    code itself.
3.  [Dependencies](Dependencies "wikilink") - Things you'll need that
    aren't part of gem5 itself.
4.  [Build System](Build_System "wikilink") - How to run or modify
    gem5's build system.
5.  [Full System and Benchmark Files](Download "wikilink") - Disk images
    for operating system and benchmark applications, and how to install
    them.
6.  [gem5 101](gem5_101 "wikilink") - Six part course covering all the
    basics of gem5 (and some advanced material too).

## Running gem5

1.  [Running gem5](Running_gem5 "wikilink") - Starting a simulation from
    the command line.
2.  [Output Files](Output_Files "wikilink") - Output obtained from
    simulation
3.  [Checkpoints](Checkpoints "wikilink"), Fast Forwarding - How to
    create Checkpoints, restore the checkpointed state, fast forward
    simulation.
4.  [Regression Tests](Regression_Tests "wikilink") - Running the
    regression tests.
5.  [SimObjects](SimObjects "wikilink") - What SimObjects are and how
    they work.
6.  [Configuration Simulation Scripts](Configuration_Simulation_Scripts "wikilink") - Explains
    how to configure the simulator and run simulations
7.  [Visualization](Visualization "wikilink") -- Tools to help visualize
    what is going on in a system

## Workloads

1.  [Compiling](Compiling_workloads "wikilink") - How to compile
    workloads to run within gem5.
2.  [Multi-programmed](Multiprogrammed_workloads "wikilink") -
    Multiprogrammed workloads in SE mode.
3.  [Multi-threaded](Multithreaded_workloads "wikilink") - Multithreaded
    workloads in SE mode.
4.  Benchmark suites
    1.  [SPEC](SPEC_benchmarks "wikilink") - SPEC benchmarks in SE mode.
    2.  [SPLASH](Splash_benchmarks "wikilink") - SPLASH benchmarks (SE
        or FS mode?)
    3.  [PARSEC](PARSEC_benchmarks "wikilink") - PARSEC benchmarks in FS
        mode.
5.  [Disk images](Disk_images "wikilink") - Setting up a disk image.
6.  [Linux kernel](Linux_kernel "wikilink") - Preparing a Linux kernel
    for use in gem5.
7.  [m5ops](m5ops "wikilink") - How to talk to the simulator from within
    a simulated workload.

## Development

1.  [Functional Testers](Functional_Testers "wikilink")
      - [Directed Test](Directed_Test "wikilink")
      - [memtest](memtest "wikilink")
      - [Garnet Synthetic Traffic](Garnet_Synthetic_Traffic "wikilink")
      - [Ruby Random Tester](Ruby_Random_Tester "wikilink")
2.  Debugging - features designed specifically to help you figure out
    what's going on.
      - [Trace-Based Debugging](Trace_Based_Debugging "wikilink"):
        figuring out what gem5 is doing using debug traces
      - [Debugger-Based Debugging](Debugger_Based_Debugging "wikilink"):
        using gdb to debug gem5
      - [Debugging Simulated Code](Debugging_Simulated_Code "wikilink"):
        debugging the system/program running on top of gem5
3.  [Coding Style](Coding_Style "wikilink")
4.  [Adding Functionality](Adding_Functionality "wikilink")
      - [Managing Local Changes with Mercurial
        Queues](Managing_Local_Changes_with_Mercurial_Queues "wikilink")
      - [Compiling Additional Code with EXTRAS](Extras "wikilink")
5.  [Source Code Documentation](Source_Code_Documentation "wikilink")
6.  [Submitting Contributions](Submitting_Contributions "wikilink")

## Infrastructure

1.  [Events](Events "wikilink")
2.  [Statistics](Statistics "wikilink")
3.  [Utility Code](Utility_Code "wikilink")
4.  [Serialization](Serialization "wikilink")

## Memory System

1.  [General Memory System](General_Memory_System "wikilink") - Shared
    infrastructure between the Classic and Ruby models
2.  [Classic Memory System](Classic_Memory_System "wikilink") -
    Description of our easily configurable, crossbar-based memory system
3.  [Ruby](Ruby "wikilink") - Description of our detailed and flexible
    memory system. Lots of information here.
      - [SLICC Overview](SLICC "wikilink")
      - [SLICC Transistion
        Guide](GEMS-gem5_SLICC_Transition_Guide "wikilink")
      - [Interconnection_Network](Interconnection_Network "wikilink")

## Full System

1.  [Devices](Devices "wikilink")
    1.  [IDE Devices](IDE_Devices "wikilink")
    2.  [NIC Devices](NIC_Devices "wikilink")
    3.  [Timers](Timers "wikilink")
    4.  [UARTs and serial
        terminals](UARTs_and_serial_terminals "wikilink")
2.  [Disks and Disk Images](Disks_and_Disk_Images "wikilink")
3.  [Interrupts](Interrupts "wikilink")

## Syscall Emulation

1.  [SE Mode](SE_Mode "wikilink")

## Instruction Execution

1.  [Execution Basics](Execution_Basics "wikilink")
2.  [Architectural State](Architectural_State "wikilink")
3.  [Address Translation](Address_Translation "wikilink")

## CPU Models

1.  [Simple CPU Model](SimpleCPU "wikilink")
2.  [Out-of-Order CPU Model](O3CPU "wikilink")
3.  [In Order CPU Model](InOrder "wikilink")
4.  [Trace CPU Model](TraceCPU "wikilink")
5.  [Adding a New CPU Model](Adding_a_New_CPU_Model "wikilink")

## ISA Implementations

1.  [Architecture Support](Architecture_Support "wikilink") -- What
    architectures are supported by gem5 and what features of them are
    implemented
2.  [Status Matrix](Status_Matrix "wikilink")
3.  [ISA Parser](ISA_Parser "wikilink")
4.  [Alpha Implementation](Alpha_Implementation "wikilink")
5.  [ARM Implementation](ARM_Implementation "wikilink")
6.  [MIPS Implementation](MIPS_Implementation "wikilink")
7.  [Power Implementation](Power_Implementation "wikilink")
8.  [SPARC Implementation](SPARC_Implementation "wikilink")
9.  [X86 Implementation](X86_Implementation "wikilink")
10. [Defining ISAs](Defining_ISAs "wikilink")
