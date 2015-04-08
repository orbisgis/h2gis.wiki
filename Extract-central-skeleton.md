#Extract central skeleton

This use case cover the extraction of a central line from polygons. This is quite different of a skeleton as the Voronoi will be used and the voronoi edges will be filtered.

```sql

-- Add some input variables
-- Epsilon is the merge distance of two close points
set @EPSILON = 2;
-- River width is the minimal river width to take account for
set @MINIMAL_RIVER_WIDTH = 20;
-- Centrality is a network importance coefficient filtering between 0 and 1.
set @RATIO_CENTRALITY = 0.0001;
-- Merge adjacent polygons, the simplify them and final densify their contours. Densification is done in order to create triangles where sides must fit into the width of the polygons. A theoretical density of 0m will create a valid skeleton of polygons.
drop table if exists watersurf_accum;
create table watersurf_accum as select ST_DENSIFY(ST_SIMPLIFY(ST_BUFFER(ST_UNION(ST_ACCUM(the_geom)), 0),@MINIMAL_RIVER_WIDTH),@MINIMAL_RIVER_WIDTH / 2) the_geom from LOIRE;
-- Explode the multipolygon into multiple rows of polygon
drop table if exists watersurf;
create table watersurf as select * from ST_EXPLODE('watersurf_accum');
create spatial index on watersurf(the_geom);
-- Create voronoi edges
drop table if exists water_voronoi;
create table water_voronoi as select ST_VORONOI(ST_TOMULTIPOINT(ST_ACCUM(THE_GEOM)), 1) the_geom from watersurf;
-- Explode the MultiLineStrings into multiple rows of LineString
drop table if exists water_voronoi_edges;
create table water_voronoi_edges as select * from st_explode('water_voronoi');
-- Keep only the voronoi edges that are inside the polygons
drop table if exists water_skel;
create table water_skel(THE_GEOM GEOMETRY) as select V.THE_GEOM THE_GEOM FROM water_voronoi_edges V WHERE (SELECT BOOL_OR(ST_CONTAINS(W.THE_GEOM, V.THE_GEOM)) FROM watersurf W WHERE v.the_geom && w.the_geom);
-- Union and simplify skeleton
drop table if exists water_skel_simple_accum;
create table water_skel_simple_accum as select ST_LINEMERGE(ST_UNION(ST_ACCUM(THE_GEOM))) THE_GEOM FROM water_skel;
-- Explode the MultiLineStrings into multiple rows of LineString with a primary key
drop table if exists water_skel_simple;
create table water_skel_simple(PK SERIAL PRIMARY KEY, THE_GEOM GEOMETRY) as select null, the_geom from ST_EXPLODE('water_skel_simple_accum');
-- Compute the graph structure from the polygons skeletons
drop table if exists water_skel_simple_accum;
drop table if exists graph_waternetwork;
drop table if exists WATER_SKEL_SIMPLE_EDGES, WATER_SKEL_SIMPLE_NODES;
call ST_GRAPH('WATER_SKEL_SIMPLE');
-- Add a graph weight being the length of skeleton edges
drop table if exists EDGES_WEIGHT;
create table edges_weight as select E.*, ST_LENGTH(THE_GEOM) weight FROM WATER_SKEL_SIMPLE_EDGES E, WATER_SKEL_SIMPLE W WHERE W.PK = E.EDGE_ID ;
-- Compute the centrality of each edges
-- This call is time and memory consuming
drop table if exists EDGES_WEIGHT_EDGE_CENT,EDGES_WEIGHT_NODE_CENT;
call ST_GraphAnalysis('EDGES_WEIGHT', 'undirected', 'weight');
drop table if exists central_skel;
-- Filter the edges using the centrality coefficient
create table central_skel as select the_geom from EDGES_WEIGHT_EDGE_CENT B, WATER_SKEL_SIMPLE W WHERE W.PK = B.EDGE_ID AND BETWEENNESS > @RATIO_CENTRALITY;
drop table if exists central_skel_filtered;

```

