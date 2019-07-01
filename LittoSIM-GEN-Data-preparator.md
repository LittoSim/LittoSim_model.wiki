# LittoSIM-GEN

## LittoSIM-GEN model

## LittoSIM-GEN data preparator
LittoSIM-GEN data preparator is a set of scripts and mapping files to transform raw data (shapefiles) gathered from different sources to a format that may be loaded into LittoSIM-GEN model inputs.

### Shapefiles and rasters

```XML
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<mapping>
<input-files>oleron_input_files</input-files>
<output-files>oleron_output_files</output-files>
<grid-cell-size>200</grid-cell-size>

<file output-name="dem.asc" input-name="mnt_oleron_2019.asc"></file>
<file output-name="rugosity.asc" input-name="oleron.n.ascii"></file>
<file output-name="roads.shp" input-name="Routes_ConvexHull.shp"></file>
<file output-name="coastline.shp" input-name="tdc.shp"></file>
<file output-name="rpp.shp" input-name="PPR.shp"></file>
<file output-name="spa.shp" input-name="zps_sic.shp"></file>

<file output-name="buildings.shp" input-name="batiments.shp">
   <attribute output-name="bld_type" type="string" length="7">
      <input-name>Type_Bat</input-name>
      <replacement value="Residential">Residential</replacement>
      <replacement value="*">Other</replacement>
   </attribute>
   <attribute output-name="bld_area" type="double" length="10">
      <input-name>Surface</input-name>
   </attribute>
</file>

<file output-name="urban_plan.shp" input-name="plu.shp">
   <attribute output-name="unit_code" type="string" length="1">
      <input-name>Occ_sol</input-name>
      <replacement value="N">1</replacement>
      <replacement value="U">2</replacement>
      <replacement value="AU">4</replacement>
      <replacement value="A">5</replacement>
   </attribute>
</file>

<file output-name="districts.shp" input-name="communes_t2bassins.shp">
   <attribute output-name="player_id" type="integer" length="1">
      <input-name>na</input-name>
      <generator>ID</generator>
   </attribute>
   <attribute output-name="dist_code" type="string" length="5">
      <input-name>INSEE_COM</input-name>
   </attribute>
   <attribute output-name="dist_sname" type="string" length="10">
      <input-name>NOM_RAC</input-name>
   </attribute>
   <attribute output-name="dist_lname" type="string" length="40">
      <input-name>NOM</input-name>
   </attribute>
   <attribute output-name="dist_pop" type="string" length="10">
      <input-name>POPUL</input-name>
   </attribute>
   <active-districts>
      <district>sttrojan</district>
      <district>stpierre</district>
      <district>dolus</district>
      <district>lechateau</district>
   </active-districts>
</file>

<file output-name="coastal_defenses.shp" input-name="OuvragesDef_V2.shp">
   <attribute output-name="dist_code" type="string" length="5">
      <input-name>INSEE_COM</input-name>
   </attribute>
   <attribute output-name="type" type="string" length="20">
      <input-name>Type</input-name>
      <replacement value="Naturel">DUNE</replacement>
      <replacement value="*">DIKE</replacement>
   </attribute>
   <attribute output-name="status" type="string" length="20">
      <input-name>Etat</input-name>
      <replacement value="bon">GOOD</replacement>
      <replacement value="moyen">MEDIUM</replacement>
      <replacement value="mauvais">BAD</replacement>
   </attribute>
   <attribute output-name="alt" type="double" length="18">
      <input-name>Altitude</input-name>
   </attribute>
   <attribute output-name="height" type="double" length="10">
      <input-name>Hauteur</input-name>
   </attribute>
</file>
</mapping>

```

### LISFLOOD files
The automatically generated file is the "bci" file that we can get from study area shapefiles (convex hull and districts).

![Capture](https://user-images.githubusercontent.com/15381143/60424317-514d7d80-9bf0-11e9-8446-e5e7b9e74d09.PNG)

The next mapping file specifies the required parameters to make automatic generation possible.
* **app-name**: application name, which will be used to name the points.
* **inputs-files**: the folder containing the convex hull and district files.
* **direction**: the side where the points will be generated (W, E, N or S).
* **segments** : the number of points in each side.

```XML
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<convex-hull-to-bci>
<app-name>Oleron</app-name>
<input-files>oleron_output_files</input-files>
<direction>E</direction>
<segments>5</segments>
<direction>S</direction>
<segments>3</segments>
</convex-hull-to-bci>
```

This mapping file is used by the following R script. Each part of the script is commented to ease understanding.

```R
# An R script for generating data to LittoSIM-GEN model
# @Authors: Ahmed
# @Description: This script generates the bci file for LISFLOOD model by reading the convex_hull and districts shapefiles
library('XML')
library('methods')
library('rgdal')
library('rgeos')
library('sp')
library('stringr')

# reading the previous config file
config_file <- xmlTreeParse(file = 'convex_hull_to_bci.xml', useInternalNodes = TRUE);
config_node <- xmlRoot(config_file);

# reading processed input files
input_folder <- xmlValue(xmlElementsByTagName(el = config_node, 'input-files')[[1]]);
if(!file.exists(input_folder)){
   stop(paste(input_folder,': input files folder does not exist!'));
}
app_name <- xmlValue(xmlElementsByTagName(el = config_node, 'app-name')[[1]]);
# list of directions
lista <- xmlElementsByTagName(el = config_node, 'direction');
directions <- c(xmlValue(lista[[1]]), xmlValue(lista[[2]]));
# list of segments
lista <- xmlElementsByTagName(el = config_node, 'segments');
my_segments <- as.integer(c(xmlValue(lista[[1]]), xmlValue(lista[[2]])));
# reading shapefiles : convex hull and districts
convex_hull <- readOGR(dsn = input_folder, layer = 'convex_hull', verbose=FALSE);
districts <- readOGR(dsn = input_folder, layer = 'districts', verbose=FALSE);
# choosing correct boonding coordinates depending on the specified directions
bounds <- convex_hull@bbox;
if (directions[1] == 'E'){
   my_bound1 <- c(bounds[1,2],bounds[2,1]);
   my_bound2 <- c(bounds[1,2],bounds[2,2]);
   if (directions[2] == 'S'){
      my_bound3 <- c(bounds[1,1],bounds[2,1]);
   } else{ # N
      my_bound3 <- c(bounds[1,1],bounds[2,2]);
   }
} else{ # W
   my_bound1 <- c(bounds[1,1],bounds[2,1]);
   my_bound2 <- c(bounds[1,1],bounds[2,2]);
   if (directions[2] == 'S'){
      my_bound3 <- c(bounds[1,2],bounds[2,1]);
   } else{ # N
      my_bound3 <- c(bounds[1,2],bounds[2,2]);
   }
}
# creating a triangle that englobes the two chosen directions (E and S for the example here)
coords 	<- matrix(c(my_bound1,my_bound2,my_bound3,my_bound1), ncol = 2, byrow=TRUE);
spoly 	<- SpatialPolygons(list(Polygons(list(Polygon(coords)), ID = "a")), proj4string= CRS(proj4string(convex_hull)));
# getting the intersection of the previous triangle with the convex without districts
# the we disaggregate polygons to choose only the biggest polygon, which is always the one that we want
my_shapes <- disaggregate (raster::intersect(spoly, convex_hull - districts));
my_shp 	<- my_shapes[1,];
for (ix in (2:length(my_shapes))){
   if(my_shapes@polygons[[ix]]@area > my_shp@polygons[[1]]@area){
      my_shp <- my_shapes[ix,];
   }
}
# calculating the intervals of each side
bounds <- my_shp@bbox;
xinterv <- (bounds[1,2] - bounds[1,1]) / my_segments[2]; # S or N
yinterv <- (bounds[2,2] - bounds[2,1]) / my_segments[1]; # E or W
# creating the bci file with required syntax
str_to_save <- "";
bnd <- bounds[2,2];
for (ix in(1:my_segments[1])){
   str_to_save <- paste(str_to_save, directions[1], '\t\t', as.integer(bnd), '\t\t', as.integer(bnd - yinterv), '\t\tHVAR', '\t\t', directions[1] , '_', app_name, ix, '\n', sep='');
   bnd <- bnd - yinterv;
}
bnd <- bounds[1,2];
for (ix in(1:my_segments[2])){
   str_to_save <- paste(str_to_save, directions[2], '\t\t', as.integer(bnd), '\t\t', as.integer(bnd - xinterv), '\t\tHVAR', '\t\t', directions[2] , '_', app_name, ix, '\n', sep=''); 
   bnd <- bnd - xinterv;
}
# writing the generated file
writeLines(str_to_save, paste(app_name,".bci",sep=''));
```