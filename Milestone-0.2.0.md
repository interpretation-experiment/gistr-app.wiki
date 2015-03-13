# Milestone 0.2.0

## Application

Essentially an engineering update, with background changes in code organization. This keeps the code clean and easy to evolve in the future.

* Rework controllers and routers, streamlining templates by leveraging:
  * [computed properties](http://emberjs.com/api/#method_computed)
  * [ember-cli-flash](https://github.com/poteto/ember-cli-flash)
  * [ember-can](https://github.com/minutebase/ember-can)
  * [ember-cli-async-button](https://github.com/dockyard/ember-cli-async-button)
  * [ember-simple-auth](https://github.com/simplabs/ember-simple-auth/)
* Regenerate base classes with the generators, to have the basic tests
* Upgrade to ember-cli 0.2.0
* Move to a [modern component suite](https://softlayer.github.io/sl-ember-components/)