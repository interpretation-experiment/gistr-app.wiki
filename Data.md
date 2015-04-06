# Data

What the data currently looks like, what it affords us, and how to question it.

## Trees preview

The trees we collect look like this:

![Tree list](https://i.imgur.com/jUgwqLt.png)

A detailed tree looks like this:

![Small tree detail](https://i.imgur.com/FAaGbCf.png)

Bonus: when selecting sentences in the tree we get the detail:

![Small tree detail with selection](https://i.imgur.com/CMcV7mo.png)

Finally a full tree looks like this:

![Full tree detail](https://i.imgur.com/rbAMNgF.png)

## Questions to the data

### Topic evolution

We can do an [LDA](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) analysis on the corpus of all sentences (or all sentences in a tree), project that in a 2D plane, and redraw the tree path from sentence to sentence in the 2D plane:

![LDA evolution](https://i.imgur.com/xILxPml.png)

**Notes**
* With a per-tree LDA, would it make any sense to stack different projections from different trees?
* With a global LDA, we might not observe any drift in topics (unless we take semantically related trees)

### Feature evolution

Long-term evolution of sentence features (grammatical complexity as syntactical tree depth, ...) and averaged word features in sentences taken as bags of words:

![Frequency and Age of Acquisition evolution](https://i.imgur.com/Sb59Mxc.png)

...the evolution of sentence plausibility (which could happen by conversion from non-plausible to plausible, or disappearance of non-plausible elements, ...) and of known reasoning fallacies (created, maintained, corrected, or lost).

With manual coding on our chosen sentences, we can examine the appearance/disappearance of elements from the sentence or story:

![Evolution of items maintained](https://i.imgur.com/fQRVyjS.png)

Finally, with any two of the above features we can again plot the tree path on a 2D plane, and extract the average drift through trees (if necessary re-projecting with a PCA).

### Author classification

With author questionnaires on social class and personality, we can look at correlations between author bias and characteristic:

![Author biases](https://i.imgur.com/2VB3yds.png)

### MemeTracker machinery

We can also apply the Memetracker/BrainsCopyPaste machinery at relatively low cost to confirm previous results:
* evolution of features when words are replaced during a reformulation,
* substitutability of features to disappearance/substitution
* substitutability of features to appearance/target-of-substitution (Jean-Philippe's idea)

## Formal cost estimation

Variables we want to control, maximizing one of them or an expression made of them:
* `r` the number of reformulations per tree we want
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

If we consider that trees are removed (not suggested any more) once they reach `r` reformulations, the total demand `D`, that is work available, always verifies
```
(2) D <= r * (t + b*u)
```

So the *proportion* `P` of not-yet-done (i.e. available) work is `D / W`, that is
```
(3) P <= (r/ur) * (t/u + b) <= (t + r*b) / ur (since u >= r+1)
```
which tends to zero if users keep playing.

If users suggest all they can, `(3)` becomes an equality, and the number `T` of experimentalist trees we fill is `(1 - P) * t`, that is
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

## Concrete data examples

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