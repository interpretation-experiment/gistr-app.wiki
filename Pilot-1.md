# Pilot 1 (based on version 0.3.3)

Participants: Camille, Telmo, Ségolène, Ariane, Marc, Karen.

## Feedback and suggestions

From Camille, Ariane, Marc, Karen, my second mid-term PhD committee made of Jean-Pierre, Nicolas, Sharon, and finally Mehdi.

**UX**
* The `play` > `sign in` > `sign up` > `profile` path loses the original `play` URL the user wanted: add a walkthrough after signing up / filling the profile.
* Add a link *below* the sign in form to suggest signing up (flash it when credentials are bad)
* The back button in the `/profile` page is not obvious: add a home button somewhere (could be next to save)
* Language-detection in the `/play` task is disturbing, and not necessary.
* Word counting is annoying in the `/play` task -- set it as a tooltip on the `Continue` button. Also clarify that in `/suggest` (e.g.: "your sentence must be at least 10 words long (type X more)")
* The credit system doesn't seem clear: numbers (e.g. how many you have left) should be explained, using [intro.js](https://usablica.github.io/intro.js/)
* A picture/drawing instead of text instructions would be better in `/play`. Also explain that it's *normal* if you didn't have the time to read. Use [intro.js](https://usablica.github.io/intro.js/).
* Add a feedback channel: [mibew](https://mibew.org/) live chat
* [x] Use a progress-clock instead of a progress-bar for all timings

**Rewriting task**
* It's not clear if punctuation and capitalization are important, so:
  * Make it clear in the instructions
  * Reflect that in the diff function (ending periods (`.`) should be ignored)
* It's energy-consuming, so generally try to make it easy and fun on the user:
  * Add a user performance score to create incentive, and [controlled] possibly a payment bonus
  * [game] Every 3 sentences, show the diff to see how well you just did; every 10 sentences, suggest to take a break and explore the trees you participated in
  * [exp] Suggest a break every 10 sentences

**Correctness**
* [exp] Set a target number of reformulations and exclude subjects that have reached it (people can't participate twice)
* [exp] Don't show trees you've participated in until the end of the experiment
* [exp] Don't explain the purpose of the experiment beforehand, do it after (remove wiki, "learn more", and other meta links)
* [game+exp] In the general questionnaire, ask how the subject heard about the game/exp (to avoid bias)
* [game+exp] Add a training phase before collecting real data

**Content**
* Shape trees with 6-7 branches with lower depth, e.g. 8, since it'll be interesting to compare between branches instead of between iteration `n` and `n+1`
* Use the launch for the next pilot also: also try a few long paragraphs, where we'll really get the gist