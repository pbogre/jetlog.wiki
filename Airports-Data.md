All airport data is taken from [ourairports.com](https://ourairports.com/), and adapted to fit the purpose of Jetlog. Their data
is updated every day, which means that, by following the steps in this wiki, it is very easy to update the data that we have
to contain the most recent changes.

Since their database includes a lot more airports that what Jetlog realistically needs, the process of adapting their
data also includes trimming it to only contain the airports that we need.

Jetlog automatically updates the `airports` table in `jetlog.db` at every launch, so all that needs to be done to update the airports data
is change the `airports.db` file in the `data` directory of the project.

## Updating the airports data

### Downloading and adapting the data

Make sure that you have downloaded `airports.csv`, `countries.csv`, and `regions.csv` from [this repo](https://github.com/davidmegginson/ourairports-data)
```sql
.import --csv airports.csv airports
.import --csv regions.csv regions
.import --csv countries.csv countries
UPDATE airports SET iso_region = (SELECT r.name FROM regions r WHERE r.code = iso_region);
UPDATE airports SET iso_country = (SELECT c.name FROM countries c WHERE c.code = iso_country);
DELETE FROM airports WHERE type = "heliport" OR type = "balloonport";
UPDATE airports SET continent = "Africa" WHERE continent = "AF";
UPDATE airports SET continent = "Antarctica" WHERE continent = "AN";
UPDATE airports SET continent = "Asia" WHERE continent = "AS";
UPDATE airports SET continent = "Europe" WHERE continent = "EU";
UPDATE airports SET continent = "North America" WHERE continent = "NA";
UPDATE airports SET continent = "South America" WHERE continent = "SA";
UPDATE airports SET continent = "Oceania" WHERE continent = "OC";
ALTER TABLE airports DROP COLUMN id;
ALTER TABLE airports DROP COLUMN elevation_ft;
ALTER TABLE airports DROP COLUMN scheduled_service ;
ALTER TABLE airports DROP COLUMN gps_code ;
ALTER TABLE airports DROP COLUMN local_code ;
ALTER TABLE airports DROP COLUMN home_link ;
ALTER TABLE airports DROP COLUMN wikipedia_link ;
ALTER TABLE airports DROP COLUMN keywords ;
DROP TABLE countries;
DROP TABLE regions;
ALTER TABLE airports RENAME COLUMN ident TO icao;
ALTER TABLE airports RENAME COLUMN latitude_deg TO latitude;
ALTER TABLE airports RENAME COLUMN longitude_deg  TO longitude;
ALTER TABLE airports RENAME COLUMN iso_country TO country;
ALTER TABLE airports RENAME COLUMN iso_region TO region;
ALTER TABLE airports RENAME COLUMN iata_code TO iata;
CREATE TABLE _airports (
icao TEXT,
iata TEXT,
type TEXT,
name TEXT,
municipality TEXT,
region TEXT,
country TEXT,
continent TEXT,
latitude FLOAT,
longitude FLOAT);
INSERT INTO _airports SELECT icao, iata, type, name, municipality, region, country, continent, latitude, longitude FROM airports;
DROP TABLE airports;
ALTER TABLE _airports RENAME TO airports;
VACUUM;
```

After the commands above are executed, you will have an sqlite database with *all* airports. For reference, here's how many airports there are for each `type` (after removing those of type `heliport` and `balloonport`):
|`type`|`COUNT(type)`|
|------|-------------|
|closed|11901|
|large_airport|476|
|medium_airport|4710|
|seaplane_base|1189|
|small_airport|41523|

### Trimming the data

I decided to remove all those with type `small_airport`, which are mostly private airports that the vast majority of Jetlog users won't need to look for. Since I noticed that those of type `closed` include large and small airports, I did a bit of a hacky trim but removing all airports with a digit in their icao code. So, here are the commands I used to trim it down to what Jetlog uses now.

```sql
CREATE TABLE trimmed_airports (
icao TEXT,
iata TEXT,
type TEXT,
name TEXT,
municipality TEXT,
region TEXT,
country TEXT,
continent TEXT,
latitude FLOAT,
longitude FLOAT);
INSERT INTO trimmed_airports SELECT * FROM airports;
DELETE FROM trimmed_airports WHERE type = "small_airport";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%0%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%1%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%2%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%3%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%4%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%5%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%6%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%7%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%8%";
DELETE FROM trimmed_airports WHERE type = "closed" AND icao LIKE "%9%";
DELETE FROM trimmed_airports WHERE type = "heliport" OR type = "balloonport" OR type = "seaplane_base";
VACUUM;
```

This is where the trimming is complete. However, this database is now missing a few entries that were in a previous version of Jetlog's airports database. For backward compatibility reasons, we re-insert those rows into this database. For these steps, make sure you have downloaded the old version of Jetlog's airports (available [at this link](https://github.com/pbogre/jetlog/raw/591e58a921adcf84fc6f35bf657c1abe7bfe85dc/data/airports.db)), and rename it to `old_airports.db`.

```sql
ATTACH DATABASE "old_airports.db" AS old;
INSERT INTO trimmed_airports
       SELECT a.*
       FROM airports a
       JOIN (
            SELECT o.icao
            FROM old.airports o
            LEFT JOIN trimmed_airports ta ON o.icao = ta.icao
            WHERE ta.icao IS NULL
       ) unmatched
       ON a.icao = unmatched.icao;
DETACH old;
DROP TABLE airports;
ALTER TABLE trimmed_airports RENAME TO airports;
VACUUM;
```

This gives us the final updated version of `airports.db`, with the following number of entries:
|`type`|`COUNT(type)`|
|------|-------------|
|closed|1202|
|heliport|91|
|large_airport|476|
|medium_airport|4710|
|seaplane_base|24|
|small_airport|2554|

Note that the steps we just completed only re-insert rows with ICAO codes that are (1) missing from `trimmed_airports` and (2) available in `airports`. This means that for those airports that are missing from both `trimmed_airports` and `airports`, will also be missing from the final database. Of these, there are `247` at the time of writing.

## Setting timezones

This script uses the `timezonefinder` python module to get every airport's timezone based on its coordinates.

```py
import sqlite3
from timezonefinder import TimezoneFinder

tf = TimezoneFinder()

# open db
con = sqlite3.connect("./data/airports.db")
cur = con.cursor()
cur.execute("SELECT icao, latitude, longitude FROM airports;")
res = cur.fetchall()

# for each airport
for r in res:
    icao = r[0]
    lat = r[1]
    lon = r[2]

    # get tz
    tz = tf.timezone_at(lat=lat, lng=lon)
    assert type(tz) == str

    # set tz in database
    cur.execute("UPDATE airports SET timezone = ? WHERE icao=?;", [tz, icao])
    cur.fetchone()
    con.commit()
```