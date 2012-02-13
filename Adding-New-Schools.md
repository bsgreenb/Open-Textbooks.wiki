While we've provided 1,114 schools for you to start with, there are thousands of more schools with scrapable, online bookstores out there.  You can easily incorporate them by simply adding them to the database.

The rows you'll need to add for a new school are:

**The Bookstore row:**

* ``Bookstore_Type_Id`` -- This points to the `Bookstore_Types` table.
* `StoreFront_URL` -- On which URL are students normally searching for textbooks?
   * Follets -- 
   * MBS --
   * ePOS --
   * CampusHub --
   * bncollege
   * Neebo --
* `Fetch_URL` -- The root URL of where our scraper is scraping from.
   * Follets -- 
   * MBS --
   * ePOS --
   * CampusHub --
   * bncollege
   * Neebo --
* `Store_Value` -- A bookstore ID value required on some systems
[write in]
* `Multiple_Campuses` - A Yes/No value indicating whether multiple stores are on one site.  Only used at bncollege
   * bncollege --
   * other systems --
* `Follett_HEOA_Store_Value` - A special Follett bookstore ID value required to get class_items at follett systems.  See the Scraping Documentation for an explanation of how its used
   * Follett --
   * other systems --

** The Campus row: **

* `Bookstore_ID` -- point it to the ID of the bookstore you just added
* `Campus_Value` -- a campus ID value required by Follet and bncollege systems
   * Follett --
   * bncollege --
   * other systems -- 
* `Program_Value` -- Identifier for "Programs" used in Follets system.
   * Follett --
   * other systems --
* `Location` -- Optional indicator of where the store is located
* `Enabled` -- Self-explanatory

** Campus_Names: **
Campuses can go by multiple names, for example "IU" and "Indiana University".  Indicate the primary one with `Is_Primary`.  You need a primary Campus_Name for a school to be enabled.

** Adding Follett_HEOA_Term_Value to Terms_Cache **
