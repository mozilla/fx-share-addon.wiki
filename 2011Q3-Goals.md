# F1 q3 goals

* minimum 1 release, stretch for 2-3 releases replacing current addon
* process and structure for fast release cycles
* at least one **new** 3rd party app for extending f1
* docs and work with 3rd party engagement, lots of previous interest we can stir up
  planning
* re-validate the F1 Roadmap w/Bryan Clark
  https://wiki.mozilla.org/Labs/F1/Roadmap
* document expected UX (or find those pages again) w/Bryan Clark

## basic overview

* go client side oauth until twitter or someone implements an alternative
* get stuff working, write a bunch of tests, then start requiring tests and reviews before merging into main branches
* after that, start making any bolder changes that need to happen

## milestone 1 (cleanup and tests)

* reimlementation of existing core f1 functionality on owa, fully client side jetpack 
* move server API into the builtin webapps (largely done for twitter/facebook)
* client side OAuth to be used initially, moving to alternatives as services come on board (largely done)
* oauthorizer initially used for oauth support (done)
* move existing tests to jetpack tests, some may now apply to owa jetpack more than f1
* figure out release process with dependencies
  (f1 bundled with owa, owa bundled with f1, or seperate distro with dependency
  issues that amo doesn't support)
* start using bugzilla again for tracking, get existing bugs closed or moved to labs/share component (bugs triaged, planning in progress)
* figure out branching/release mechanism for inter*project dependencies (in progress)
* reexamine multiple account support
* settle on postmessage mechanism and get it implemented (eg. Mark Hammonds work
  on using jetpack ports?) (schedule something with myk)
* f1 based auth
  
## milestone 2 (refine and release)

* owa based auth defined, implemented if possible
* start requiring tests with pushes and reviews before merging feature branches
* initial security/privacy reviews
* experimental 'release' to discover on what release issues we may run into
* usertesting.com for new ui vs. old ui?
* help with baseline of unit tests in owa jetpack
* get a release out

## milestone 3/future (nice-to-have/stretch)

* create list of f1 functionality, if any, to be moved into owa (e.g. page info
  used for gathering share data could be a useful component in owa) w/mhanson
* extract important parts of oauthorizer into f1 (or owa?)
* better jetpack integration
* shift remaining f1 addon functionality into owa and/or web content to make a fully
  webapp f1 experience (ie. mediator as a webapp rather than addon)

## Open questions

* what to do about url shortening
* google+?
  * we should get in touch with their team to talk about the API in a similar way to the gmail team
* yahoo vs. gmail (if gmail cannot provide non-smtp api)
* client side oauth support for facebook?  fb TOS still doesn't technically allow for client side oauth
