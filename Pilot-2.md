# Pilot 2

Based on `gistr@0.7.1`, `spreadr@0.12.0`.

On 17/12/2016, on Prolific Academic.

Goals: make sure the re-implementation in Elm works well, and instructions are understood correctly.

## Lessons

* The re-implementation works
* Use a small number of submissions to start a launch, so as to catch any left-over bugs without blowing the whole launch
* Properly measure the time needed for the whole experiment. If participants time out as per the maximum time allowed, Prolific Academic will send the experiment to other people, leading us to have more participants than asked for.
* Discovered a bug in the questionnaire in IE10/11 (fixed in `0.7.4`). The lesson here is to restrict the experiment to tested browsers only, and indicate that in the instructions.
* Tree shaping needs some work to be made more robust (i.e. less collisions in branches)
* Send users directly to the Prolific ID registration page, not the experiment home page
* Improved instructions had some effect on spam, but the problem is not completely solved