## Frontend Routes

Components will be organized:

* `Root`
    * `App`
        * `NavBar` - has conditional logic depending on url, houses `SearchBar`
        * main component

Switch logic will be used to ensure that the following routes only render necessary components in the main component.

* `/`
    * `HomePage`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/portfolio`
    * `AccountGraph`
    * `Sidebar`
        * `Holdings`
        * `WatchList`
    * `News`
* `/assets/:assetId`
    * `AssetShow`
        * `AssetGraph`
        * `AssetInfo`
        * `BuySellWatchForm`

