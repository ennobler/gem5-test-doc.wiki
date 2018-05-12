## Release Issues

  - Release notes are done
  - Ship release today
  - BK license expires (Nate is working on HG)

## Cache Issues

  - Multi-level coherence doesn't work which makes DMAs break
  - Need memtester to do DMAs from another side of the bus
  - Fix WriteInvalidate
      - If a writeback crosses a write invalidate need to drop writeback
  - Need to use a single block cache in the bridge to cache blocks going
    back and forth to deal with partial blocks.

## Stuff that needs to get done now

  - Cache
      - Steve: Remove CSHRs
        [flyspray1](http://www.m5sim.org/flyspray/task/69)
        [flyspray2](http://www.m5sim.org/flyspray/task/201)
  - Bus Bridge
      - Ali: Add small cache to deal with partial DMAs
        [flyspray](http://www.m5sim.org/flyspray/task/261)
  - Fix clock edge stuff
      - Nate: Implement clock stuff for all SimObjects based on
        container [flyspray](http://www.m5sim.org/flyspray/task/269)
      - Use this clock stuff everywhere we have "curTick + 1" now, esp.
        in cache and bus
        [flyspray](http://www.m5sim.org/flyspray/task/270)

## New stuff that needs to be fixed

  - O3
      - Kevin: O3 nack support (only needed if hooked directly to
        memory) [flyspray](http://www.m5sim.org/flyspray/task/258)
      - Gabe: LSQ coherence (needed for non-Alpha ISAs)
        [flyspray](http://www.m5sim.org/flyspray/task/268)
  - Bus
      - Ron: Make snooping true/false as opposed to a range
        [flyspray](http://www.m5sim.org/flyspray/task/266)
      - Gabe: Bus needs to handle responses even when bus is blocked for
        requests [flyspray](http://www.m5sim.org/flyspray/task/267)
      - Bus cleanup [flyspray1](http://www.m5sim.org/flyspray/task/254)
        [flyspray2](http://www.m5sim.org/flyspray/task/257)
        [flyspray3](http://www.m5sim.org/flyspray/task/253)