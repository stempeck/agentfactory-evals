# pre-elevation/ — the Dimensions analyst's first pass, archived

`elevation_assessment.md` returned the verdict **Frame-lift required** on 2026-11-29 while the
Design Dimensions analyst was still writing its first pass. That pass was produced in the frame
the verdict lifts away from (one long-lived factory, cleaned between trials), so it was stopped
and archived here, as the design-v7 formula prescribes.

- `api.md` is the only file the first pass had written when it was stopped. It is partial.
- Nothing here is an input to the design. The re-spawned analyst may read it as a revision base,
  and must re-verify every claim it carries over.
- The binding frame is Candidate 0 of `../elevation_assessment.md`: a trial's start state is
  constructed, never cleaned (one factory per trial from an image, one throwaway repository per
  trial), under the invariant "nothing a trial can write is readable by a later trial".
