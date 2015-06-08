# Development

## Current iteration

**Architectural changes**
* [x] [#14](https://github.com/interpretation-experiment/gistr-app/issues/14) Separate game and experiment (integrated with Prolific Academic) flavours. For the moment the game flavour is left aside.
* [x] [#5](https://github.com/interpretation-experiment/gistr-app/issues/5) Define an experiment lifecycle mechanism through which the users go. Use this to track what the users have completed and what they need to unblock the next step (i.e. what should be shown to them, what they must do before anything else, etc.)
  * [x] [exp] [#23](https://github.com/interpretation-experiment/gistr-app/issues/23) Set a target number of reformulations and exclude subjects that have reached it (people can't participate twice)
  * [x] [exp] [#24](https://github.com/interpretation-experiment/gistr-app/issues/24) Tree access depends on the lifecycle and staff status
  * [x] [exp] [#25](https://github.com/interpretation-experiment/gistr-app/issues/25) Don't explain the purpose of the experiment beforehand, do it after (remove wiki, "learn more", and other meta links)

**UX / affordances**
* [x] [#15](https://github.com/interpretation-experiment/gistr-app/issues/15) The `play` > `sign in` > `sign up` > `profile` path loses the original `play` URL the user wanted: add a walkthrough after signing up / filling the profile. This should also explain the credit system numbers with [intro.js](https://github.com/thefrontside/ember-introjs)
* [x] [#16](https://github.com/interpretation-experiment/gistr-app/issues/16) Add a link *below* the sign in form to suggest signing up (flash it when credentials are bad)
* [x] [#17](https://github.com/interpretation-experiment/gistr-app/issues/17) Home buttons in all level 1 urls (especially, make it obvious in `profile`), back button in level 2 urls
* [x] [#18](https://github.com/interpretation-experiment/gistr-app/issues/18) Remove language-detection in the `play` task (not necessary)
* [x] [#19](https://github.com/interpretation-experiment/gistr-app/issues/19) Clarify word counting in the `play` task: set it as a tooltip on the `Continue` button.
* [x] [#20](https://github.com/interpretation-experiment/gistr-app/issues/20) Clarify word counting that in `suggest`: set "your sentence must be at least 10 words long (type X more)"
* [x] Use a progress-clock instead of a progress-bar for all timings
* [x] [#21](https://github.com/interpretation-experiment/gistr-app/issues/21) Use an animated drawing or [intro.js](https://github.com/thefrontside/ember-introjs) instead of text instructions in `play` (also explain that it's *normal* if you didn't have the time to read).
* [x] ~~[#22](https://github.com/interpretation-experiment/gistr-app/issues/22) Add [mibew](https://mibew.org/) live chat as a feedback channel~~
* [x] [#10](https://github.com/interpretation-experiment/gistr-app/issues/10) UI to set email, change username, change and reset password
* [x] [#12](https://github.com/interpretation-experiment/gistr-app/issues/12) Develop tree viz a little more
  * [x] [#13](https://github.com/interpretation-experiment/gistr-app/issues/13) Add diffing
* [x] [#33](https://github.com/interpretation-experiment/gistr-app/issues/33) Use [ember-autoresize](https://github.com/paddle8/ember-autoresize)
* [x] [#37](https://github.com/interpretation-experiment/gistr-app/issues/37) Add a global progress bar in play in exp mode
* [x] [#38](https://github.com/interpretation-experiment/gistr-app/issues/38) Properly warn when the exp itself starts (going out of training)

**Task**
* It's energy-consuming, so generally try to make it easy and fun on the user:
  * [x] [#27](https://github.com/interpretation-experiment/gistr-app/issues/27) Add a user performance score to create incentive
  * [x] ~~[exp] [#28](https://github.com/interpretation-experiment/gistr-app/issues/28) Add a payment bonus~~
  * [x] [game] [#29](https://github.com/interpretation-experiment/gistr-app/issues/29) Every 3 sentences, show the diff to see how well you just did; every 5 sentences, suggest to take a break and explore the trees you participated in
  * [x] [#30](https://github.com/interpretation-experiment/gistr-app/issues/30) Suggest a break every 10 sentences
* [x] [#26](https://github.com/interpretation-experiment/gistr-app/issues/26) Add a training phase to `play`
* [x] [#4](https://github.com/interpretation-experiment/gistr-app/issues/4) Distraction task between reading and writing ("disjunctive reasoning problem"?)

**Pretasks**
* Pretasks to be completed [exp] before playing or [game] to keep playing after a given time:
  * [x] ~~[#6](https://github.com/interpretation-experiment/gistr-app/issues/6) A reading/writing speed test~~
  * [x] ~~[#11](https://github.com/interpretation-experiment/gistr-app/issues/11) Adjust read/write time factors accordingly~~
  * [x] [#7](https://github.com/interpretation-experiment/gistr-app/issues/7) A memory span test
  * [x] [#8](https://github.com/interpretation-experiment/gistr-app/issues/8) General questionnaire including demographics (age, gender, CSP), and how the subject heard about the game/exp (to avoid bias)

**Content**
* [x] Shape trees with 6-7 branches with lower depth, e.g. 8, since it'll be interesting to compare between branches instead of between iteration `n` and `n+1`
* [ ] [#31](https://github.com/interpretation-experiment/gistr-app/issues/31) Use the launch for the next pilot also: also try a few long paragraphs, where we'll really get the gist

**Launch**
* [ ] [#32](https://github.com/interpretation-experiment/gistr-app/issues/32) Choose authentication and payment options


## Next iteration

This iteration is still to be discussed depending on the results we obtain. It should focus on diversification of tasks and work on the inclusion of context. It features:

* Rework of the /play screen to modularize tasks,
* New tasks:
  * Variation of preceding text,
  * Proximity rating between sentences (=spam control), pausing a tree until the last submission is validated