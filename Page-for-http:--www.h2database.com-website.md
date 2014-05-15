This page will be provided to h2database in order to give documentation on Geometry type and spatial index.

# Spatial features

When [JTS Topology Suite](http://tsusiatsoftware.net/jts/main.html) jar is provided H2 is able to handle geometry type and spatial index.

Download [JTS 1.13](http://search.maven.org/remotecontent?filepath=com/vividsolutions/jts/1.13/jts-1.13.jar) and place it in the h2 bin directory.Then edit h2.sh:
```bash
#!/bin/sh
dir=$(dirname "$0")
java -cp "$dir/h2-1.4.178.jar:jts-1.13.jar:$H2DRIVERS:$CLASSPATH" org.h2.tools.Console "$@"
```
Run the sh, the web console will be opened.

Here the SQL to create a spatial table:
```mysql
CREATE TABLE GEOTABLE( GID SERIAL, THE_GEOM GEOMETRY);
INSERT INTO GEOTABLE(THE_GEOM) VALUES ('POINT(500 505)');
INSERT INTO GEOTABLE(THE_GEOM) VALUES ('LINESTRING(550 551, 525 512, 565 566)');
INSERT INTO GEOTABLE(THE_GEOM) VALUES ('POLYGON ((550 521, 580 540, 570 564, 512 566, 550 521))');
```

In order to create a spatial index(RTREE):
```mysql
CREATE SPATIAL INDEX GEOTABLE_SPATIALINDEX ON GEOTABLE(THE_GEOM);
```

The `&&` operator is like the PostGIS one. It will do a geometry **envelope** intersection test:
```mysql
SELECT * FROM GEOTABLE WHERE THE_GEOM && 'POLYGON ((490 490, 536 490, 536 515, 490 515, 490 490))'
```
The evidence of spatial index usage:
```mysql
EXPLAIN SELECT * FROM GEOTABLE WHERE THE_GEOM && 'POLYGON ((490 490, 536 490, 536 515, 490 515, 490 490))'
-- Result
SELECT
    GEOTABLE.GID,
    GEOTABLE.THE_GEOM
FROM PUBLIC.GEOTABLE
    /* PUBLIC.GEOTABLE_SPATIALINDEX: THE_GEOM && 'POLYGON ((490 490, 536 490, 536 515, 490 515, 490 490))' */
WHERE INTERSECTS(THE_GEOM, 'POLYGON ((490 490, 536 490, 536 515, 490 515, 490 490))')
```
The spatial index is stored on disk if the table is not a memory table. Otherwise it will be stored in memory.