# Milestone 0.2.0

## Application

Essentially an engineering update, with background changes in code organization. This keeps the code clean, up to date with the libraries used, and easy to evolve in the future.

* [x] Upgrade to ember-cli 0.2.0
* [x] Move to a [sl-ember-components](https://softlayer.github.io/sl-ember-components/)
* [ ] Rework controllers and routers, streamlining templates by leveraging:
  * [x] [activate-deactivate events](http://emberjs.com/blog/2014/12/08/ember-1-9-0-released.html#toc_activate-and-deactivate-events)
  * [x] [chained else blocks](http://emberjs.com/blog/2015/02/07/ember-1-10-0-released.html#toc_chained-else-blocks)
  * [ ] [dependency injection and service lookup](http://emberjs.com/guides/understanding-ember/dependency-injection-and-service-lookup/)
  * [ ] [computed properties](http://emberjs.com/api/#method_computed)
  * [x] [ic-ajax](https://github.com/instructure/ic-ajax)
  * [x] [pnotify](http://sciactive.com/pnotify/#demos-simple) or [ember-cli-flash](https://github.com/poteto/ember-cli-flash)
  * [ ] [ember-can](https://github.com/minutebase/ember-can)
  * [ ] [ember-cli-async-button](https://github.com/dockyard/ember-cli-async-button)
  * [ ] Prepare for [component helper](http://emberjs.com/blog/2015/02/07/ember-1-10-0-released.html#toc_component-helper) with [block params](http://emberjs.com/blog/2015/02/07/ember-1-10-0-released.html#toc_block-params)
* [ ] Regenerate base classes with the generators, to have the basic tests