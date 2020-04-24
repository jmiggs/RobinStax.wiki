# Front End Routes

Components are organized as follows:
* Root
  * App
    * Navbar
    * Quicklook (will render either quickmenu or quickorder)
      * QuickMenu (this is where the user can see owned assets, and can select his/her watchlists to view)
      * QuickOrder (where users can buy/sell assets)
    * Main Component
    * Footer

Routes listed below will be defined in `App`. The component each route will render is also listed below each route, along with sub-components The components below will render below the `Navbar`, to the left of the `Quicklook`.

* /
  * `Welcome`
* /portfolio/:userid
  * `Portfolio`
    * `Dashboard`
    * `Top Movers`
    * `News`
* /login
  * `SessionForm`
* /signup
  * `SessionForm`
* /assets/:assetid
  * `AssetComponent`
* /lists/:listid
  * `ListComponent`
    * `ListComponentItem`


Note: considering nesting assetcomponent under portfolio..





