Welcome to the SensorThingsServer wiki!

## Features
Features are listed on their own [page](Features).

## Tips & Tricks
* Improving performance when filtering on Thing/properties or Observation/parameters: [Jsonb columns](Jsonb-columns)
* By default, only primary and foreign keys have indices on them. If your database grows large
and you notice a significant slowdown, you should check which queries you use most, and 
add indices for those queries. A very common one is probably for 
Datastreams(x)/observations?$orderby=phenomenonTime desc
  ```
  CREATE INDEX "OBS-DS_ID-PHTIME_SE-O_ID"
    ON "OBSERVATIONS"
    USING btree
    ("DATASTREAM_ID", "PHENOMENON_TIME_START" DESC, "PHENOMENON_TIME_END" DESC, "ID");
  ```

## Experimental Features
These features are not (yet) part of the SensorThings API.
* Time comparison functions [SensorThings API Issue #2](https://github.com/opengeospatial/sensorthings/issues/2)
:  Adds the functions before, after, starts, finishes, during, meets, overlaps as described here: [https://github.com/hylkevds/SensorThingsAPI/blob/timeFunctions/15-078r6.html](http://htmlpreview.github.io/?https://github.com/hylkevds/SensorThingsAPI/blob/timeFunctions/15-078r6.html)