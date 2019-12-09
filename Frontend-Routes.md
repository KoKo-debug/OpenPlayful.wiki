Components are organized as follows:

* `Root`
     * `App`
          * `NavBar`
          * (main component here)
          * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
    * `SearchForm`
    * `FeaturedCafeIndex`
        * `CafeIndexItem`
    * `FeaturedCityIndex`
        * `CafeIndexItem`


* `/login`
    * `SessionForm`

*`/signup`
    * `SessionForm`

* `/users/:userId`
    * `Profile`
         * `FavoriteComponent`
         * `ReservationComponent`

* `/cafes`
   * `CafeIndex`

* `/cafes/:cafeId`
   * `CafeShow`
   * `ReviewIndex`
      * `ReviewIndexItem`
   * `ReservationForm`