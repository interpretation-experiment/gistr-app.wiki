# Milestone 0.3.0

## Application

This is the first version we can put to test on a serious sample. Main changes are:

* [x] Cleanup of the task text
* [x] Read/write timings are proportional to the number of words in the sentence
* [x] Reformulation streaks stop every `c` reformulations to tell the user they can suggest a new sentence
* [x] Copy-paste is prevented by the UI
* [x] Sentence selection is implemented:
  * [x] Full trees are suggested only if there are no incomplete trees left
  * [x] Trees are grown so as to have few root branches (e.g. 5), then only linear growth of a given length (e.g. 10)
* [x] Tree visualization is started, and:
  * [x] Users can explore the trees they suggested, and the trees they participated in
  * [x] Users don't have access to trees they haven't suggested or participated in
  * [x] Staff can explore everything