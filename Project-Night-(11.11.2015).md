# Ember Open Source Project Night (11/11/2015)
Welcome!  Please, grab a computer and pitch in!  Feel free to edit, adjust or otherwise change the page below to help as the evening goes on.  As you decide which item you want to work on, please tag the item with your username (and optionally whether you think it's a multi-person project).  That way we can hit the big items and make sure we don't duplicate work.

## Initial thoughts (open for discussion)
For bigger projects (such as guides), I would suggest we open pull requests against this repo (instead of the main one) so that we can collaborate together without needing pull requests to be merged on the main repo.  Then, once we've done an initial round of changes, Kyle or I will send in a pull request from this repo.  If we need another repo forked under the `ember-denver` user so the same thing can be done, just pipe up :smiley: 

## Documentation
The items below are ordered in rough priority, but please choose what interests you:

- [new tutorial about Ember](https://github.com/emberjs/guides/pull/801).  Probably easiest to tackle this with folks taking specific pages. The docs team would love the help, but may subject your writing to significant editorial revision. As long as credit via commits isn't your goal, **please**, dive in!  Latest tutorial branch (as of a few days ago) is visible here: http://development.ember-guides.divshot.io/tutorial-v2.2.0/

   - rough outline is discussed here: https://github.com/emberjs/guides/pull/801

- a number of docs tweaks that could be made: https://github.com/emberjs/guides/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22

- complete deprecation notices for 1.13: https://github.com/emberjs/website/issues/2256

- website docs: https://github.com/emberjs/website/issues?q=is%3Aopen+is%3Aissue+label%3Adocumentation

- ember CLI docs issues: https://github.com/ember-cli/ember-cli/issues?q=is%3Aopen+is%3Aissue+label%3Adocs

## Design work:

- new guides design is almost finished, but if you see bugs here, input is welcome: https://github.com/emberjs/guides/pull/650  Currently visible here: http://development.ember-guides.divshot.io/redesign-v2.2.0/

- build the initial HTML / CSS for this "Features/ Builds" page: https://github.com/emberjs/website/pull/2393

- design a new "Welcome to Ember" initial splash page https://github.com/ember-cli/ember-cli/issues/4977 
This may or may not actually be desired by the core team, so it's possible work here will be ignored. Might be worth putting up a mockup without actually building the HTML / CSS ...


## Infrastructure work
This may be a combination of Ruby and/or JS build tweaks, often involving Middleman

- any of the items listed here are up for grabs: https://github.com/emberjs/guides/issues?q=is%3Aopen+is%3Aissue+label%3Ainfrastructure

## Coding issues I've noticed
These items could use some help (there are plenty of other ones too), but may get rapidly more complex (diving deeper in Ember).

- remove unneeded folders when deleting in Ember-CLI: https://github.com/ember-cli/ember-cli/issues/3933#issuecomment-152675643

- move an old Ember globals app to Ember-CLI for the Builds page: https://github.com/emberjs/website/pull/2393#issuecomment-150272479 - https://github.com/ember-cli/ember-cli/issues?q=is%3Aopen+is%3Aissue+label%3A%22Low+hanging+Fruit%22  This one looks like fun ;-)