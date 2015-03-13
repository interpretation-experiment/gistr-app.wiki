# Milestone 0.1.0

## Application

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

## Data

### Examples

[FIXME] do schematic drawings of how the sentences flow

The data we collect consists in trees of sentences that users successively read and rewrote (in the single read-write task). A sentence looks like this (irrelevant metadata is stripped out):
```json
{
    "id": 6,
    "created": "2015-03-02T14:25:34.141145Z",
    "profile": 3,
    "parent": null,
    "children": [12, 15, 20, 42],
    "text": "Whereas sensations are private and individual, representations are public and social.",
    "language": "english"
}
```

And the corresponding tree looks like this (irrelevant metadata stripped out):
```json
{
    "id": 4,
    "sentences": [6, 12, 15, 20, 42, 45],
    "profiles": [3, 1, 6, 7, 10, 12],
    "network_edges": [
        { "source": 6, "target": 12 },
        { "source": 6, "target": 15 },
        { "source": 6, "target": 20 },
        { "source": 6, "target": 42 },
        { "source": 42, "target": 45 },
    ]
}
```

### Formally

[FIXME] what do we maximize (`t`? `r`? `t+y`?)? There's also a time component because we want full trees early on.

Goals to maximize:
* `r` the number of reformulations per tree we want

Variables:
* `t` the number of trees created by us experimentalists
* `y` the number of trees suggested by users with paid credits (i.e. not the free ones they have at the beginning), which should be able to grow without limit

Costs:
* `u` the number of users
* `ur` the number of reformulations per user

Parameters to adjust:
* `c` the cost of a suggestion credit
* `b` the base credit per user

The cost of a suggestion credit is exactly the number of reformulations per tree (any other value would tend towards many empty trees, or many full trees), so `c = r`.

The total work we get done is `W = u*ur`, and we have
```
(1) W = u*ur >= y*r (with u >= r+1 to be able to fill trees with distinct users)
```
since demand created by the paid suggested trees (`y*r`) absorbs itself in the suggestion cost.

If we consider that trees are removed (not suggested any more) once they reach `r` reformulations (which is not the case yet), the total demand `D`, that is work available, always verifies
```
(2) D <= r * (t + b*u)
```

So the *proportion* `P` of not-yet-done (i.e. available) work is
```
(3) P <= (r/ur) * (t/u + b) <= (t + r*b) / ur (since u >= r+1)
```
which tends to zero if users keep playing.

If users suggest all they can, `(3)` becomes an equality, and the number `T` of experimentalist trees we fill is `(1 - P) * t`, that is:
```
(4) T = t * (1 - (r/ur) * (t/u + b))
```
and the number `Tu` of user-suggested trees we fill is
```
(5) Tu = u*ur / r - T
```

### Numerically

**Paid case:**
* With 50 users each paid for 1 hour at 7€/h, at about 2 reformulations per minute and no suggestions at all (i.e. 120 reformulations/user), with a goal of 20 reformulations per tree
* **Total cost is 350€**
* We get **300 trees** with 20 reformulations per tree

**Non-paid case, i.e. users that keep playing:**
* With 50 users each doing 20 reformulations per day, initial credit at 2, with a goal of 20 reformulations per tree
* If users don't suggest anything and keep playing, **we need 6 days to fill our 300 trees** (20 reformulations/tree)
* If users really play and start suggesting to their full possibilities, and we want 300 of our own trees to be filled, i.e. `T = 300`, then `(4)` gives us `ur = (t/u + b) * r*t / (t - 300)`. With `t = 500`, we have `ur = 600`, i.e. 30 user days: **we need a month to fill our 300 trees**, and (from `(5)`) **we get an additional 1200 full user trees**.

### Questions for the data

* We can immediately apply the Memetracker/BrainsCopyPaste machinery:
  * evolution of features when words are replaced during a reformulation,
  * substitutability of features to disappearance/substitution
  * substitutability of features to appearance/target-of-substitution (Jean-Philippe's idea)
* Long-term evolution of sentence features (grammatical complexity as syntactical tree depth, ...) and averaged word features in sentences taken as bags of words
* With manual coding on our chosen sentences, examine:
  * Evolution of sentence plausibility (which could happen by conversion from non-plausible to plausible, or disappearance of non-plausible elements, ...)
  * Evolution of known reasoning fallacies (created, maintained, corrected, or lost)