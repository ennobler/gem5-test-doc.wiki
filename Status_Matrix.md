The follow six tables describe the current state of component
combinations in gem5.

## Color Key

|                          |
| ------------------------ |
| Definitely does not work |
| Might work               |
| Should work              |
| Definitely works         |
| Unknown                  |
|  |

## Notes

Below [Classic](Classic_Memory_System "wikilink") and
[Ruby](Ruby "wikilink") refers to the two memory systems that we have in
gem5. [MI](MI_example "wikilink"), [MESI](MESI_Two_Level "wikilink") and
[MOESI](Ruby#SLICC_+_Coherence_protocols: "wikilink") (multiple flavors)
are the coherence protocols that are supported in Ruby memory system.
Then we have the CPU models: [AtomicSimple](SimpleCPU "wikilink"),
[TimingSimple](SimpleCPU "wikilink"), [InOrder](InOrder "wikilink") and
[O3](O3CPU "wikilink").

Numbers in the squares below refer to the following notes:

1.  Ruby does not support atomic-mode accesses
2.  The MI_example protocol cannot support LL/SC semantics
3.  Classic caches do not support x86 locked (atomic RMW) accesses. The
    AtomicSimple CPU model enforces atomic RMW accesses itself, so this
    only affects correctness for timing-mode CPU models.

## ISA Support Matrices

***THIS PAGE WAS LAST UPDATED IN 2015. IT IS LIKELY OUT OF DATE. USE
THIS AS A GUIDELINE.***

### Alpha

| Processor    | Memory System |
| ------------ | ------------- |
| Model        | System        |
| MI_example  | MOESI_hammer |
| AtomicSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| TimingSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| InOrder      | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| O3           | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
|  |

### ARM

| Processor    | Memory System |
| ------------ | ------------- |
| Model        | System        |
| MI_example  | MOESI_hammer |
| AtomicSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| TimingSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| InOrder      | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| O3           | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
|  |

### x86

| Processor    | Memory System |
| ------------ | ------------- |
| Model        | System        |
| MI_example  | MOESI_hammer |
| AtomicSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| TimingSimple | SE            |
| multi        | Note 3        |
| FS           | uni           |
| multi        | Note 3        |
| InOrder      | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| O3           | SE            |
| multi        | Note 3        |
| FS           | uni           |
| multi        | Note 3        |
|  |

### SPARC

| Processor    | Memory System |
| ------------ | ------------- |
| Model        | System        |
| MI_example  | MOESI_hammer |
| AtomicSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| TimingSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| InOrder      | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| O3           | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
|  |

### PowerPC

| Processor    | Memory System |
| ------------ | ------------- |
| Model        | System        |
| MI_example  | MOESI_hammer |
| AtomicSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| TimingSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| InOrder      | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| O3           | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
|  |

### MIPS

| Processor    | Memory System |
| ------------ | ------------- |
| Model        | System        |
| MI_example  | MOESI_hammer |
| AtomicSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| TimingSimple | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| InOrder      | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
| O3           | SE            |
| multi        |               |
| FS           | uni           |
| multi        |               |
|  |