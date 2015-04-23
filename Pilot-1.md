# Pilot 1 (based on version 0.3.3)

Participants: Camille, Telmo, Ségolène, Ariane, Marc, Karen.

## Feedback and suggestions

From Camille, Ariane, Marc, Karen.

**UX**
* The `play` > `sign in` > `sign up` > `profile` path loses the original `play` URL the user wanted: add a walkthrough after signing up / filling the profile.
* Add a link *below* the sign in form to suggest signing up (flash it when credentials are bad)
* The back button in the `/profile` page is not obvious: add a home button somewhere (could be next to save)
* Language-detection in the `/play` task is disturbing, and not necessary.
* Word counting is annoying in the `/play` task -- set it as a tooltip on the `Continue` button. Also clarify that in `/suggest` (e.g.: "your sentence must be at least 10 words long (type X more)")
* The credit system doesn't seem clear: numbers (e.g. how many you have left) should be explained, using [intro.js](https://usablica.github.io/intro.js/)
* A picture/drawing instead of text instructions would be better in `/play`. Also explain that it's *normal* if you didn't have the time to read. Use [intro.js](https://usablica.github.io/intro.js/).
* Add a feedback channel: [mibew](https://mibew.org/) live chat

**Rewriting task**
* It's not clear if punctuation and capitalization are important, so:
  * Make it clear in the instructions
  * Reflect that in the diff function (ending periods (`.`) should be ignored)
* It's energy-consuming, so generally try to make it easy and fun on the user:
  * Add a user performance score to create incentive, and possibly a payment bonus in the controlled version
  * In the game version: every 3 sentences, show the diff to see how well you just did; every 10 sentences, suggest to take a break and explore the trees you participated in. In the controlled version: suggest a break every 10 sentences