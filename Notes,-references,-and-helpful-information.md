## Postgresql
* On unique columns that allow null values:  
  [postgresql documentation](https://www.postgresql.org/docs/9.0/static/sql-createtable.html)  
  > `UNIQUE` (column constraint)  
  > `UNIQUE ( **column_name** [, ... ] )` (table constraint)  
  > The UNIQUE constraint specifies that a group of one or more columns of a table can contain only unique values. 
  The behavior of the unique table constraint is the same as that for column constraints, with the additional 
  capability to span multiple columns.
  >
  > **For the purpose of a unique constraint, null values are not considered equal.**
  >
  > Each unique table constraint must name a set of columns that is different from the set of columns named by any 
  other unique or primary key constraint defined for the table. (Otherwise it would just be the same constraint 
  listed twice.)

## Google Maps API
* Reference links:
  * [Simple click event](https://developers.google.com/maps/documentation/javascript/examples/event-simple)
  * [create endpoint on click and calculate route from origin](https://developers.google.com/maps/documentation/javascript/examples/event-poi)
  * [Waypoints in directions](https://developers.google.com/maps/documentation/javascript/examples/directions-waypoints)
  * [DirectionsRenderer options](https://developers.google.com/maps/documentation/javascript/reference/3/#DirectionsRendererOptions)
  * [Setting the map type](https://developers.google.com/maps/documentation/javascript/maptypes#BasicMapTypes)
  * [Searching for addresses](https://developers.google.com/maps/documentation/javascript/geocoding)
  * [Marker offsets](https://stackoverflow.com/questions/39830700/google-map-marker-offset)
  * [Export map as a static image](https://developers.google.com/maps/documentation/static-maps/)
  * [Resizing map to fit marker bounds](https://stackoverflow.com/questions/19304574/center-set-zoom-of-map-to-cover-all-visible-markers)

## HTML
* [Placeholder text on input fields](https://stackoverflow.com/questions/1626107/text-in-html-field-to-disappear-when-clicked)
* [Using calcs in CSS](https://stackoverflow.com/questions/11225912/make-div-height-occupy-parent-remaining-height)

## Rails
* [Seeding data from multiple files](https://medium.com/@ethanryan/split-your-rails-seeds-file-into-separate-files-in-different-folders-3c57be765818)

## CSS / Sass
* [Sass live reload](https://shift.infinite.red/how-to-set-up-sass-live-reloading-in-rails-using-style-injection-366f979564bc)