This wiki page provides some information on the functionality of each page in Jetlog.

## Home

The homepage of Jetlog displays some short stats at the top and a large world map. 

The map can be panned and zoomed, and it shows all of your flights with dots for visited airports and lines for trajectories of flights. The way that lines and markers in the map are displayed can be customized in the [settings](https://github.com/pbogre/jetlog/wiki/Usage#settings).

## New flight

This page allows you to create a new flight. Note that the only required fields are the two airports and the (departure) date.

You can attempt to automatically fetch the flight's origin and destination airport by typing the flight number in its respective field and pressing the "Fetch" button.

Airport inputs will show suggestions once you start typing >2 letters.

If you set the arrival time to a time that is lower to the departure time (this means that both of those values are specified), the arrival date will automatically be set to the departure date +1 day (unless you specified one yourself).

You can attempt to set a flight's connection by pressing the "Fetch" button next to the "Connection" label. This will look for flights in between 1 day earlier and 2 days later than the departure date of the current flight, and whose origin airport is equal to the current flight's destination airport. It will also ignore flight-pairs that are quick roundtrips, i.e. where the connection's destination is equal to the original flight's origin. Note that this means that you can only set a flight's connection once the connection flight exists.

The calculation of the flight duration and distance is handled automatically, but can be edited after creating the flight.

## All flights

This page shows a table with the data of your flights. By default, the latest 50 flights are shown, but this can be changed with the filters.

Clicking on a flight will bring you to the single flight view, where you can see all information about a flight, as well as edit it or delete it.

**When editing a flight's distance, remember that the value you input should be in kilometers**.

## Statistics

This page shows all the statistics for your flight. By default this shows statistics for *all* flights, but you can restrict these to a time frame using the filters.

## Settings

### Import

Allows you to import flights. More details in the [importing page](https://github.com/pbogre/jetlog/wiki/Importing)

### Export

Allows you to export flights for **your user only**, even if you are an admin. This means that each user is responsible for their own data.

### Your User

View basic data about your user. You may edit your username and/or password, or log out. 

> Note: editing your username will force you to log out

### User Management (admins only)

Lets you view and edit data for all other users, including administrators.

### Customization

* **Frequency based marker**: When enabled, the airport markers in the world map will increase in size based on the number of visits.
* **Frequency based line**: When enabled, the flight lines in the world map will increase in size based on the number of visits.
* **Show visited countries**: When enabled, visited countries will be highlighted in all world maps. A visited country is one where you have been at an airport in that country which was not for a connection flight.
* **Use metric units**: When enabled, display units using metric system. Note that even when disabled, you should still input all distance values using the metric system.
* **Use airport timezones for duration**: When enabled, the duration of a flight will be calculated taking the airports' timezones into account.

### Utilities (automations)

* **Compute flight connections**: This utility will try to automatically set all the `connection` fields for your flights. If a flight has multiple possible connections, then that flight will be skipped (and you can manually update it in its page)
* **Fetch missing airlines**: This utility will go through all your flights which have a `flight_number` field but no airline, and attempt to fetch the airline using the flight number and the adsbdb API. If the flight number cannot be found by this (external) API, then the flight is skipped.