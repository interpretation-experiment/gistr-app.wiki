# Milestones

Version numbers for both gistr (frontend) and spreadr (backend) follow the [semver](http://semver.org/) standard to track how the two talk to each other. The version numbers below are those of gistr (the app running in the browser):

## 0.2.0

## 0.1.0

### Application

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

### Data

#### Examples

The data we collect consists in trees of sentences that users successively read and rewrote (in the single read-write task). A sentence looks like this (irrelevant metadata is stripped out):
```json
{
    "id": 6, 
    "created": "2015-03-02T14:25:34.141145Z", 
    "profile": "3", 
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

#### Questions

#### Orders of magnitude