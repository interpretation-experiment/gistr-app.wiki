# Milestone 0.7.x

Focused on rewriting the whole frontend in Elm, then on many UI adjustments to drive up the final data quality.

## Application

**Infrastructure**

* Reimplement most of the app in Elm (excluding tree exploration and reports, left out for now)
* Setup unit tests for business logic, and browser (selenium) tests for integration and concurrency testing

**Additions**

* Add possibility for user feedback through an always-available comment box
* Add spell- and punctuation-checking (US + UK) to the write phase of the experiment, backed by spreadr
* Add image and text instructions corresponding to spreadr's new jabberwocky mode
* Force users to go through the complete experiment instructions before starting reformulations

**General improvements**

* Greatly refine tree shaping robustness, to avoid collisions in branches (which led to badly placed sentences)
* Improve instructions, writing feedback, and all affordances, and generally work a lot on all phrasings related to users' understanding of what we're asking them
* Remove clocks from experiment read and task phases, to make it all less stressful

## Server

**Configuration**

* Make analysis configuration cleaner
* Make experiment configuration finer-grained, adding task and tree-shaping options
* Add a jabberwocky flag to the site configuration, advertised in the meta view, which activates or deactivates spell-checking on new sentences
* Make `read_factor` and `write_factor` floats for finer control over the read/write tasks

**Views**

* Return private view of user whenever applicable
* Give profile sentence and tree counts per bucket, instead of global

**Additions**

* Add education level to questionnaire
* Add possibility for feedback-comments
* instead of sampling any tree for the client, serve a "free tree": that is, sample among trees that have timed out, or that have received a sentence for their last serving, or among all trees if none of the previous exist. This helps a lot in avoiding collisions in tree branches.
* Validate new sentences for spelling and spurious punctuation