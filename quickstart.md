---

layout: docs

title: Quick-start

prev_section: dev/home

next_section: 

permalink: /docs/dev/quickstart/

---

Download H2GIS standalone jar [latest binary package](http://jenkins.orbisgis.org/job/H2GIS-Deploy/lastSuccessfulBuild/artifact/h2-dist/target/h2gis-standalone-bin.zip)

Unzip and run the jar by clicking on it or using the run.sh.
Find the h2 sql client on https://localhost:8082.
Click on `Connect` to open a test database located on your user folder.

To initialize spatial capabilities:

{% highlight sql %}
CREATE ALIAS IF NOT EXISTS SPATIAL_INIT FOR
    "org.h2gis.h2spatialext.CreateSpatialExtension
        .initSpatialExtension";
CALL SPATIAL_INIT();
{% endhighlight %}

You can open a shape file:

{% highlight sql %}
CALL FILE_TABLE('/home/user/myshapefile.shp','tablename');
{% endhighlight %}

You can then show the content:
{% highlight sql %}
SELECT * FROM TABLENAME;
{% endhighlight %}

