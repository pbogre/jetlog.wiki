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
INSERT INTO _airports (icao, iata, type, name, municipality, region, country, continent, latitude, longitude) SELECT icao, iata, type, name, municipality, region, country, continent, latitude, longitude FROM airports;
DROP TABLE airports;
ALTER TABLE _airports RENAME TO airports;
VACUUM;
```

After the commands above are executed, you will have an sqlite database with *all* airports. For reference, here's how many airports there are for each `type` (after removing those of type `heliport`, of which there are **a lot**):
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
DELETE FROM airports WHERE type = "small_airport"
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%0%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%1%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%2%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%3%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%4%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%5%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%6%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%7%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%8%";
DELETE FROM airports WHERE type = "closed" AND icao LIKE "%9%";
VACUUM;
```