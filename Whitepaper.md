# Whitepaper

**General question:** the study of interpretation in particular contexts, and the effects it has at the global scale. How (linguistic) information is interpreted, that is, made sense of by people.

In short: **"What sense is made of what, and what follows from that at large scale."**

Interpretation is a kind of attention/perception, that is exploration of the environment. It's a process of exploring information (through educated attention) and putting it to use in the current task. This in turn involves, to name a few, and at different levels:

* Interactions: relating to people involves several tasks; e.g. trying to look good to someone (based on what you believe that person thinks) is a task that will influence how you perceive what they say. Meaning seems to be most of the time a shared property that emerges from the interaction.
* Cognitive biases in general: for some tasks we often make recurrent and predictable mistakes (see e.g. [Kahneman & Tversky, 1996](http://psy2.ucsd.edu/~mckenzie/KahnemanTversky1996PsychRev.pdf) [not-read]), because of low-level processes involved in the task.
* Metaphors: reasoning and idea-association are closely related to basic metaphors that permeate everyday language (like 'up' is 'more', 'later' is 'forward', etc.).

## Experiment Breakout

**General goal:** explore some interpretation effects, at the single and cumulative levels, in tasks involving sentence repetition or reformulation. We'll explore from the bottom-up, adding new measures and conditions as we go.

To do this, we build an experiment where subjects repeatedly interpret and transform textual content in various situations and tasks. This can be:
* Content we selected for the experiment
* Content newly suggested by the subjects
* Content already interpreted and transformed by previous subjects; this leads to a kind of broken-telephone situation, where each piece of initial content gives rise to a tree of successive interpretations.

**Measures**
* Effect of different word- and sentence-level features on a given sentence repetition task. We'll see how features are transformed and how they cross-influence each other. Features we'll examine:
  * Word complexity and features (age of acquisition, number of letters, ...; absolute value as well as with respect to sentence average),
  * Grammatical complexity (measured as tree depth),
  * Idea complexity and plausibility (manually coded),
  * Presence of known reasoning fallacies (manually coded).
* Modulation of these effects by context (location, ambient noise, hour of the day, number of people around),
* Effect of task variation (though still repetition-like) on a given informational content, that is what biases are present for which task. Tasks we'll examine:
  * Varying textual context preceding the sentence, examining the same features as above,
  * Varying instructions and incentives pushing users to comply with the instructions (see biases evolve with training); this is the door to later inclusion of context and the study of meaning in social interaction.

## Planned development

The experiment presents itself as an online [Game With a Purpose](https://en.wikipedia.org/wiki/GWAP) where people can freely register and participate. The gamification aspects are likely to come later, once the experimental aspects are stable and implemented. This lets us start experimenting on paid ([Prolific Academic](https://prolificacademic.co.uk/)) or volunteer ([Crowd Crafting](http://crowdcrafting.org/)) platforms, and later open up to platform-free participation.

Technically, it's a web application that runs in the browser and can also be packaged as a native app for Android and FirefoxOS. The backend to this app is [spreadr](https://github.com/interpretation-experiment/spreadr): it receives, stores, and dispatches content to the app. Version numbers of both gistr (frontend) and spreadr (backend) follow the [semver](http://semver.org/) standard to track how the two talk to each other.

The version numbers below are those of gistr (the app running in the browser):

### 0.2.0

### 0.1.0

First usable version. It supports:
* User registration, login and logout (no support for changing the password, setting a recovery email address, or deleting an account, yet).
* A minimal profile page where the user sets her mothertongue; she must fill this to participate (and is redirected to the profile page until complete). Currently only English, French, Spanish, German, and Italian are supported, and anything else is defined as "Other".
* A minimal page for suggesting new sentences:
  * Suggesting a new sentence costs one *suggestion credit*, and this system regulates how many sentences a user can suggest: users start with 5 free suggestion credits, and receive 1 credit for every 10 sentences they interpret.
* A minimal single-task (read-and-rewrite) interpretation page:
  * A sentence in the user's mothertongue is presented with limited time to read it; an intermediary task is then presented (empty for the moment), after which the user must rewrite the sentence with limited time.
  * Once finished, the page loops back to a new sentence.
  * If there are no more available sentences the app suggests that the user propose new sentences, if she has credits to do so.

The sentence-suggestion and -rewriting pages try to automatically detect the language the sentence is written in; the user can also manually set the language if the system is wrong. In practice:
* Users can suggest new sentences in any language,
* In the current rewriting task a sentence must be rewritten in the same language as the original.

The sentences presented to the user are randomly selected in a two-step process.

1. A sentence *tree* is randomly selected among trees the user hasn't participated in. Language-wise, the following happens:
  * Users whose mothertongue is "Other" receive trees in English where at least one "Other"-mothertongue user has participated.
  * The rest of the users receive trees in their own mothertongue where no "Other"-mothertongue user has participated. This effectively partitions participation into trees where all participants have the same known (and supported) mothertongue, and trees in English where all participants have the "Other"-mothertongue. That second category consists exactly of the trees created in English by "Other"-mothertongue users; any tree created by an "Other"-mothertongue user in a language other than English will never be touched.
2. A sentence is randomly selected from the selected tree. This is planned for change in future versions, because we want to shape trees to have few, long branches (which this method doesn't do).