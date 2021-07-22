**Planned features:**

* [x] Improved filtering and sorting of materials
    * Allow sorting/displaying on(after filtering):
        * Engineer unlocking, blueprint, irrelevant
        * Relevant(Engineer unlocking incorporated), irrelevant(Engineer unlocking incorporated)
        * Alphabetical
    * Allow filtering on:
        * All engineer unlocking + blueprint
        * Only required engineer unlocking + blueprint 
        * All engineer unlocking
        * Only required engineer unlocking
        * Blueprint
        * Irrelevant

* [x] Improve updating of application
    * Add uuid so installer can update with remembering existing install path
    * Try to incorporate a project to auto update on launch and use deltas, like discord

* [ ] Add material locations
    * This may be a very big list, so initially only for engineer unlocking materials
    * [ ] Add material locations based on datamining EDDN

* [x] Add blueprint engineers
    * Show at the blueprints, which engineers can craft it and whether you unlocked them

* [x] Ordering of Materials
    * [x] list materials horizontal first (current)
    * [x] list materials vertical first (new)

* [x] Remember settings
    * Remember screen size
    * Remember screen state max/min
    * Remember preferences

* [x] Add localization for game locales

* [ ] Game overlay
    * Needs investigation.

* [x] Dark mode
    * https://stackoverflow.com/questions/49159286/make-a-dark-mode-with-javafx

* [x] Wishlist
    * "Add to wishlist" button on blueprints
    * New selectable main view with only selected blueprints and sum of materials
    * Option to remove items from the wishlist

* [x] Auto remove items from wishlist after crafting

* [x] Commander selection

* [x] Other
    * [x] lombok support
    * [x] logging framework
    * [ ] linux/proton support/build targets