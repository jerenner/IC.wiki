**Notes on changes made in IC**<br>
_04/07/18_

- `VoxelCollection` is now implemented like `TrackCollection` and `HitCollection`: it takes the event time and number and implements a `store` method to write the collection to a file; `Blob` and `Track` no longer inherit from `VoxelCollection`
- `HitCity` now performs corrections on voxels, and the corrected energy is stored as `Ec` in the `Hit` class
- `NtupleCity` inherits directly from `HitCity`
- `true_voxels_writer` has been changed to `voxels_writer` and is to be used for both true and reconstructed voxels

Note that things are still not so organized.  In particular, `create_ntuple_event`:
1. Calls `create_hits_event` from its superclass `HitCity`
2. Calls a Paolina function to voxelize and then makes a `VoxelCollection` from the results
3. Calls another Paolina function 
4. Makes an `NtupleCollection` from scratch
5. Returns all 4 Collection objects as one which will later have to be split apart and written with their respective writers in an `ntuple_writer` function

The problem is we want one city that performs several functions (produce hits, voxelize, make tracks, and make the ntuple) but `PCity` is designed so that ideally each city does one single thing.

**Ideas**<br>
_03/07/18_

One potential approach is to make Thekla essentially an extended version of Penthesilea - that is, it reads in PMaps rather than Penthesilea hits.  This is sensible because in any reasonable analysis, stopping at the uncorrected hits is unlikely to be useful.  Thekla should essentially write (perhaps we can make these options that can be turned on and off):

- uncorrected hits
- corrected hits
- voxel and extreme information
- a DST ("Ntuple") similar to the Kr DST but containing all of the relevant information for a long-track analysis

The approach would then be to add to `base_cities` several cities to get the following inheritance: 

`HitCity` --> `CorrectedHitCity` --> `TrackCity` --> `NtupleCity`

It looks like `TrackCity` has already been added but is incomplete.  We could also skip the `CorrectedHitCity` altogether if we store the corrected energy in the `Hit` object and compute it in `HitCity`.

Since all of these will inherit from `PCity`, they will all follow a common event loop:

- read event PMap
- filter event 
- create event DST (with a function `create_dst_event` defined in the named class)
- write event DST (using a writer defined in the named class)

`HitCity` already has defined a function `create_hits_event` to create an event DST in a named city that is built off of it.  We can write something similar for `TrackCity`, but it will require the information from `create_hits_event` (or the equivalent we write for `CorrectedHitCity`) to perform its tasks, so we will need to call it from the similar function (perhaps `create_voxels_event`) in `TrackCity`.  For `NtupleCity`, we will need the information from both `CorrectedHitCity` and `TrackCity`.  Should we take this approach of "cascading" the information down through the class hierarchy, or was there a different approach in mind?  It is unclear from what is currently written in `TrackCity` what the current philosophy is.