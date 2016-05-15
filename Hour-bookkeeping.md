*Note that dates are in dd/mm/yyyy format*

Total hours: 99.5 hours

------------------------------

#### 19.3.2016

**5 hours**

* Reading (and familiarizing myself with) about providing multi-language support in a website in general and 
specifically in a Rails app.
* Reading about plenty of miscellaneous stuff (For example customizing bootstrap + saving images) that I'd like 
to implement in the app.
* Of course, some planning on how to go about the project.

------------------------------

#### 20.3.2016

**8 hours**

* Reading some more still about the earlier subjects plus a lot of reading about inheritance in a Rails app.
* Starting the project, setting up for multi-language support, setting up travis, heroku and
automatic deployment etc etc.
* Creating controller, model and views for Region.

------------------------------

#### 25.3.2016

**4 hours**

* Setting up Coveralls and Code Climate
* Reading about the municipality structure in Finland
* Doing some documentation and project planning in general

------------------------------

#### 26.3.2016

**6 hours**
* Several small things, like setting up fallbacks for translations, file structure for locales, adding website link attribute to Region, put in more translations etc etc.
* Taking FactoryGirl gem into use
* Creating controller, model and views for municipality
* Making some Capybara tests for Region and Municipality
* Seeding the development database with all Finnish regions and a bit of info on some of them
* Implementing Bootstrap

------------------------------

#### 27.3.2016

**1 hour**
* Some translations and ability for users to give/edit region's website link 
* Doing some tests
* Reading still a bit more about the structure of Finnish municipalities

------------------------------

#### 27.3.2016

**1 hour**
* Some translations and ability for users to give/edit region's website link 
* Doing some tests
* Reading still a bit more about the structure of Finnish municipalities

------------------------------

#### 29.3.2016

**1 hour**
* Looking up solutions to and reading about gems for authenticating users

------------------------------

#### 15.4.2016

**2 hours**
- Looking up solutions to and reading about gems for authenticating and authorizing users
- creating resources for user


------------------------------
#### 14.4.2016 
(??, I must've marked the date for this wrong (should've updated this wiki consistently and not leave it to the last day), but anyway the hours are correct though seem little - I had some problems with Cancancan gem)

**4 hours**
- testing authorization
- refactoring

------------------------------

#### 16.4.2016

**12 hours**
- refactoring and testing
- creating resources for session
- validations for user (and a lot of testing)
- translations
- implementing authorization.

------------------------------

#### 19.4.2016
**0.5 hour**
- creating resources for Place

------------------------------

#### 21.4.2016
**1.5 hours**
- looking at inheritance options a bit more and how the multi-table gem used works
- creating model for Restaurant (subclass of Place)

------------------------------

#### 5.5.2016

**2,5 hours**
- adding a main page
- cleaning up the navbar and making tabulous handle all of it

------------------------------

#### 6.5.2016
**1 hour**
- looking at inheritance some more still (how to handle views cleverly, preferably without having to create them separately for each kind of place)

------------------------------

#### 11.5.2016
**8 hours**
- resources for restaurants
- resources for ratings
  - user can rate places from a given place's page
  - only admins can see all the ratings
  - bunch of minor stuff - translations, authorizations, proper redirects etc etc
  - validations for place and rating
  - tests for place
  - ratings done at a place's page (and pondering why it didn't render the proper view when creation failed)

------------------------------

#### 12.5.2016
**7 hours**
- failed rating creation redirects back to the place's site along with the rating's error message (+ fix allowing rating's creation in the first place)
- writing tests
- average ratings for place
- top rated places stub for municipality
- a lot of time spent on debugging some really strange behavior of acts_as gem while testing that method

------------------------------

#### 13.5.2016
**10 hours**
- continuing to debug some really behavior of the MTI gem used in test (or maybe of Rails, or maybe my own mess up somewhere)
- doing the method for municipalities' top rated places properly and writing some more tests for it
- municipality's page shows the top rated
- tests for the municipality page
- installing bower
- installing and setting up angular (took time to debug some things)
- municipality's page shows all of the municipality's places and lets the user search them with angular

------------------------------

#### 14.5.2016
**12 hours**
- fixing some problems:
  - Angular not showing data before reloading
  - Heroku not having migrations done (had forgotten to set it done automatically on deployment)
  - Angular not working in production at all due to the minified version used which results in some stuff breaking
  - Angular $location service messing with Rails's turbolinks resulting in not being able to switch pages
- ..and then struggling again with Angular not working in production due to Angular's $injector being unable to resolve some required dependency (added after I solved that earlier problem).
- debugging signout button - it'd seem that Angular is interfering with jquery_ujs, making the signout button to do GET request instead of DELETE

- putting all places to the places page with angular and putting in a search function for them
- getting locale info to the links of the places with angular
- ..and taking that locale info out from the links (the $location service used to get it caused too many problems)

- adding some bootstrap styles to the views
- changing users page a little (users can see only admins, admins can see all)

------------------------------

#### 15.5.2016
**13 hours**
- decorating the site
- users can change password from their profile page
- current password must be given when entering new password
  - username can't be changed
  - fixing some tests regarding this
- only commented ratings seen on the ratings page
- Municipalities have location which is shown in Google Maps in municipality's page
- Municipalities page shows municipalities through Angular and lets you search for them
- shows only top rated restaurants at the places page
- tests for the method handling the top rated restaurants
- created resources for brewery, subtype of Plase
- top breweries visible on the places page
- tests for the top breweries method
- looked up at various objects for capybara tests to work with Angular (ended up just disabling those tests for now, after trying out a couple of options)
- some minor improvements to general visuals and functionality