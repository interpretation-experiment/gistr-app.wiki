# Milestone 0.3.0

## Application

This is the first version we can put to test on a serious sample. Main changes are:

* [x] Cleanup of the task text
* [x] Read/write timings are proportional to the number of words in the sentence
* [x] Reformulation streaks stop every `suggestion_cost` reformulations to tell the user they can suggest a new sentence
* [x] Copy-paste is prevented by the UI
* [x] Sentence selection is implemented:
  * [x] Full trees are suggested only if there are no incomplete trees left
  * [x] Trees are grown so as to create a target number of branches (with priority to branching over filling), then linearly grow any branch that hasn't reached a target depth (with priority to incomplete branches), then grow any branch (independently of their length)
  * [x] The tree shaping parameters come from the server, and can be easily changed at runtime through the admin interface
* [x] Tree visualization is started, and:
  * [x] Users can explore the trees they suggested, and the trees they participated in
  * [x] Users don't have access to trees they haven't suggested or participated in
  * [x] Staff can explore everything