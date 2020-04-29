# LittoSIM-GEN
LittoSIM-GEN is a project that aims at extending the LittoSIM model to many territories in metropolitan France (low sandy coasts, estuary coasts, cliff coasts, ...). LittoSIM is a participatory simulation platform that aims at modeling the effects of coastal flooding on inhabited areas and the impact of land use management and defense measures on the extent of flood events.

## LittoSIM-GEN model
LittoSIM is implemented as a participatory computer game through a set of agent-based models under the GAMA platform. The graphical interface of LittoSIM uses the features of GAMA. Network communications use the Apache ActiveMQ wrapper to run the game between different participants over the network. The flooding module integrates a 2D hydrodynamical model called LISFLOOD-FP.

## LittoSIM-GEN data
LittoSIM is a data-specific model that needs predefined data files and formats to run correctly. These files represent different spatial aspects of the study area that are deemed necessary to approach the problem of coastal flooding management.

The next table lists all the necessary files to run the LittoSIM model. Files marked as primary must be downloaded from dedicated geospatial databases to provide real relevant data (districts, urban_plan, land_cover, buildings, coastal_defenses, coastline, spa, rpp, dem, and file.bdy). Some files (roads, water) are optional and can be omitted as they serve only for visualization purposes.

The other files marked as secondary in the table (convex_hull, buffer_in_100m, land_use, rugosity, and file.bci) are created based on primary shapefiles using GIS and data processing techniques.

|File|Type|Nature|Description|
|----|----|------|-----------|
|districts|shapefile|primary|the districts of the study area|
|convex_hull|shapefile|secondary|a rectangular buffer enveloping the study area|
|buffer_in_100m|shapefile|secondary|a buffer of 100m inside the districts’ shape|
|land_use|shapefile|secondary|a grid of land use and planning cells|
|urban_plan|shapefile|primary|the local urban plan (PLU: Plan Local d’Urbanisme) specifying the town planning|
|land_cover|shapefile|primary|the Corine Land Cover (CLC) specifying the land cover type|
|buildings|shapefile|primary|the buildings of the study area|
|roads|shapefile|primary|lines representing principal roads (optional)|
|water|shapefile|primary|lines representing principal rivers (optional)|
|coastline|shapefile |primary|a line representing the coast|
|coastal_defenses|shapefile |primary|dunes and dikes protecting the coast|
|spa|shapefile|primary|natural and special protected areas|
|rpp|shapefile|primary|the risk prevention plan of flooding risk areas|
|dem|raster|primary|the digital elevation model (soil altitude) grid|
|rugosity|raster|secondary|soil roughness (resistance to water) grid|
|file.bdy|text|primary|a time series of the water elevation scenario|
|file.bci|text|secondary|geographical boundaries of the domain|

The LittoSIM model require these files to have a specified data structure as depicted in the next table. Besides theses attributes, all shapefiles have an additional automatic ID of type integer.

|File|Attribute|Type|Values|Description|
|----|---------|----|------|-----------|
|districts|dist_code|String||unique code of the district|
|         |dist_pop|Double||total population|
|buildings|bld_type|String|{Residential, Other}|type of the building|
|urban_plan|unit_code|Integer|[1,5]|PLU type of the area|
|land_cover|cover_type|Integer|{111, …, 523}|CLC type (44 classes)|
|coastal_defenses|dist_code|String||district code of the object|
|                |type|String|{Dike, Dune}|type of the object|
|                |status|String|{Good, Medium, Bad}|status of the object|
|                |alt|Double||the altitude of the object|	
|                |height|Double||height of the object|			
|land_use|unit_code|Integer|[1,5]|type of the cell|
|        |sub_type|Integer||sub-type of the cell|
|        |unit_pop|Integer||the population of the cell|
|        |dist_code|String||district code of the cell|


## LittoSIM-GEN data compiler
LittoSIM-GEN data compiler is a couple of processing script (R) and configuration (XML) files to transform raw data (shapefiles and rasters) gathered from different sources to the structure required by LittoSIM inputs (previous tables).

### Shapefiles and rasters
#### Mapping configuration file (XML)
The following XML file is conceived to allow the structuration and the mapping (linking) between input and output data. XML tags make the correspondance between input files/attributes, their output format/name, and precise the transformations to make. 

```XML
<!-- @Authors: Ahmed Laatabi
     @Description: This file stores the structures and the
     mapping of LittoSIM input and output data -->

<?xml version="1.0" encoding="UTF-8" standalone="no" ?>

<mapping>
    <app-name>rochefort</app-name>
    <!-- Folders to read and write files -->
    <input-files>rochefort_input_files</input-files>
    <output-files>rochefort_output_files</output-files>
    <!-- The land use grid size. 200 means the cells will be 200mx200m -->
    <grid-cell-size>200</grid-cell-size>

    <!-- shape files that need no attributes. An ID of type integer is generated for each file -->
    <file output-name="roads.shp" input-name="routes.shp"></file>
    <file output-name="coastline.shp" input-name="TCH.shp"></file>
    <file output-name="rpp.shp" input-name="PPR.shp"></file>
    <file output-name="spa.shp" input-name="ZPS.shp"></file>
    <file output-name="water.shp" input-name="COURS_D_EAU.shp"></file>
    <file output-name="dem.asc" input-name="recalcul_mnt_val_pt.asc"></file>

    <!-- Each file/attribute is read as [input-name] and renamed to [output-name] -->
    <!-- replace replaces attribute values -->  
    <file output-name="buildings.shp" input-name="BATIMENT.shp">
        <attribute output-name="bld_type" type="string">
            <input-name>USAGE1</input-name>
            <replace value="Résidentiel">Residential</replace>
            <replace value="*">Other</replace>
        </attribute>
    </file>

    <file output-name="urban_plan.shp" input-name="sig_agglo_PLU_ZONE_URBA_c.shp">
        <attribute output-name="unit_code" type="string">
            <input-name>typezone</input-name>
            <replace value="N">1</replace>
            <replace value="NA">1</replace>
            <replace value="Nh">1</replace>
            <replace value="Nj">1</replace>
            <replace value="Nr">1</replace>
            <replace value="U">2</replace>
            <replace value="UA">2</replace>
            <replace value="AU">4</replace>
            <replace value="AUb">4</replace>
            <replace value="AUc">4</replace>
            <replace value="A">5</replace>
            <replace value="Ax">5</replace>
            <replace value="AUs">7</replace>
        </attribute>
    </file>
	
    <file output-name="land_cover.shp" input-name="CLC18_FR.shp">
        <attribute output-name="cover_type" type="string">
	    <input-name>CODE_18</input-name>
        </attribute>
    </file>
    
    <file output-name="districts.shp" input-name="COMMUNE_clip_m_Charente2.shp">
        <attribute output-name="dist_code" type="string">
	    <input-name>INSEE_COM</input-name>
	</attribute>
	<attribute output-name="dist_pop" type="integer">
	    <input-name>POPULATION</input-name>
	</attribute>
        <!-- codes of the active districts (the area that will be played in the game) -->
        <active-districts>
            <district>17299</district>
            <district>17353</district>
            <district>17375</district>
            <district>17484</district>
        </active-districts>
    </file>

    <file output-name="coastal_defenses.shp" input-name="defense_cote1_JS_nonull.shp">
        <attribute output-name="dist_code" type="string">
            <input-name>GroupID</input-name>
        </attribute>
        <attribute output-name="type" type="string">
            <input-name>Position</input-name>
            <replace value="Digue levee">DIKE</replace>
            <replace value="*">DUNE</replace>
        </attribute>
        <attribute output-name="status" type="string">
            <input-name>etat</input-name>
            <replace value="*">GOOD</replace>
        </attribute>
        <attribute output-name="alt" type="double">
            <input-name>MAX_POINT_</input-name>
        </attribute>
        <attribute output-name="height" type="double">
            <input-name>Height</input-name>
        </attribute>
    </file>
	
    <!-- The rugosity grid is generated as a raster of nrowsxncols with a resolution,
     based on the land_cover file. manning tags replaces each value of the land cover
     classes with the corresponding manning coefficient -->
    <rugosity>
        <nrows>472</nrows>
        <ncols>730</ncols>
        <resolution>20</resolution>
        <manning value="111">0.12</manning>
	<manning value="112">0.12</manning>
	<manning value="121">0.12</manning>
	<manning value="122">0.12</manning>
	<manning value="123">0.12</manning>
	<manning value="131">0.04</manning>
	<manning value="142">0.03</manning>
		
	<manning value="211">0.032</manning>
	<manning value="231">0.04</manning>
	<manning value="242">0.06</manning>
	<manning value="243">0.04</manning>
		
        <manning value="311">0.15</manning>
		
        <manning value="411">0.055</manning>
	<manning value="421">0.055</manning>
	<manning value="423">0.025</manning>
	
	<manning value="511">0.025</manning>
	<manning value="512">0.025</manning>
	<manning value="522">0.025</manning>
	<manning value="523">0.02</manning>
    </rugosity>
</mapping>
```

#### Processing script file (R)
The following processing script reads the previous configuration file and transforms source data according to the target structure and to the set of transformations to make.

```R
#############################################################################
# R script for generating input data to the LittoSIM model		    #
# @Authors: Ahmed Laatabi        	                          	    #
# @Description: this script processes input files to adapt fields           #
# and parameters to the required form based on the XML input configuration  #
# file. It also generates the following files:	                            #
#  + land_use.shp		                                            #
#  + convex_hull.shp		                                            #
#  + buffer_in_100m.shp			                                    #
#  + rugosity.asc 		                                            #
# + {app_name}_start.asc		                                    #
#############################################################################
# necessary packages to run the script 
library('XML')
library('methods')
library('rgdal')
library('rgeos')
library('sp')
library('stringr')
library('raster')
```

```R
# reading the XML mapping configuration file
mapping_file <- xmlTreeParse(file = 'mapping_rochefort.xml', useInternalNodes = TRUE);
mapping_node <- xmlRoot(mapping_file);
app_name <- xmlValue(xmlElementsByTagName(el = mapping_node, 'app-name')[[1]]);

# reading input and output folders names
if(length(xmlElementsByTagName(el = mapping_node, 'input-files')) == 0){
   stop('input-files folder is not specified in the mapping file!');
}
input_folder <- xmlValue(xmlElementsByTagName(el = mapping_node, 'input-files')[[1]]);
if(!file.exists(input_folder)){
   stop(paste(input_folder,': input files folder does not exist!'));
}
output_folder <- xmlValue(xmlElementsByTagName(el = mapping_node, 'output-files')[[1]]);
if(!file.exists(output_folder)){
	dir.create(output_folder);
}

# list of files to process in the configuration file
listOfFiles = xmlElementsByTagName(el = mapping_node, 'file');
if(length(listOfFiles) == 0){
   stop('No files in the mapping configuration file');
}
```

Getting the list of shapefiles, creating missing data + renaming and converting existing attributes to required names and types.

```R
#for each file that needs transformation
for(i in(1:length(listOfFiles))){
   input_file_name <- xmlGetAttr(listOfFiles[[i]],'input-name');
   output_file_name <- xmlGetAttr(listOfFiles[[i]],'output-name');
			
   # checking if the file exists
   if(file.exists(paste(input_folder, input_file_name, sep='/'))){
      ###########################
      # the file is a shapefile #
      ###########################
      if(grepl('.shp', input_file_name)){
         print(paste('file',input_file_name,'..... OK (shapefile)'));
         # getting file name without extension
         input_file_without_ext <- substr(input_file_name,1,str_locate(input_file_name,'.shp')[1,1]-1);
			
         # reading the shape file
         shape_file <- readOGR(dsn = input_folder, layer = input_file_without_ext, verbose=FALSE);
         # correcting projection to Lambert-93 (epsg:2154) (<<Topology>>)
         if(is.na(proj4string(shape_file))){
            proj4string(shape_file) <- CRS('+init=epsg:2154');
         }else{
            shape_file <- spTransform(shape_file, CRS('+init=epsg:2154'));
         }

         # processing attributes of the shapefile 
         processed_atts <- c(); # list of processed attributes
			
         # list of relevant (LittoSIM) attributes in the file
         listOfAttributes = xmlElementsByTagName(el = listOfFiles[[i]], 'attribute');
         # if no attributes, we omit this code block
         if(length(listOfAttributes) != 0){
            for(j in(1:length(listOfAttributes))){
               # getting attribute parameters 
               attribute_input_name <- xmlValue(listOfAttributes[[j]][['input-name']]);
               attribute_output_name <- xmlGetAttr(listOfAttributes[[j]],'output-name');
					
               # if a new attribute is to be created (<<Generate>>)
               if(attribute_input_name == 'na'){
                  attribute_generator <- xmlValue(listOfAttributes[[j]][['generate']]);
                  if(attribute_generator == 'ID'){
                     #generating the attribute as an ID
                     shape_file$new_attribute_id  <- 1:length(shape_file);
                     names(shape_file)[names(shape_file) == 'new_attribute_id'] <- attribute_output_name;
                     # add this attribute to list of processed attributes
                     processed_atts <- c(processed_atts, attribute_output_name);
                     print(paste('attribute',attribute_output_name,'has been created'));
                  }
               }
               # if the is not to be created, we check that it exists in the shapefile
               else if(attribute_input_name %in% names(shape_file)){		
               # converting the attribute to the required output name and format (integer, double, or string)
               # (<<Rename>>)
               names(shape_file)[names(shape_file) == attribute_input_name] <- attribute_output_name;
               # (<<Convert>>)
               attribute_type <- xmlGetAttr(listOfAttributes[[j]],'type');
               switch(attribute_type,
               'integer'={
               shape_file@data[attribute_output_name][[1]] <- 
                              as.integer(shape_file@data[attribute_output_name][[1]]);
		print(paste('attribute',attribute_input_name,'converted to',attribute_output_name,'(integer)'));
		},
		'double'={
		shape_file@data[attribute_output_name][[1]] <- 
                              as.double(shape_file@data[attribute_output_name][[1]]);
		print(paste('attribute',attribute_input_name,'converted to',attribute_output_name,'(double)'));
		},
		'string'={
		shape_file@data[attribute_output_name][[1]] <-
				as.character(shape_file@data[attribute_output_name][[1]]);
		print(paste('attribute',attribute_input_name,'converted to',attribute_output_name,'(string)'));
		},
		);
```
Replacing values and deleting unused attributes : 
```R
		# processing attribute values to replace with LittoSIM data (<<Replace>>) 
		listOfReplacements <- xmlElementsByTagName(el = listOfAttributes[[j]], 'replace');
		   if(length(listOfReplacements) > 0){
		   already_replaced_values <- c(); # to manage the generic replacement (*)
		   for(k in(1:length(listOfReplacements))){
		   value_to_replace <- xmlGetAttr(listOfReplacements[[k]],'value');
		   new_value <-  xmlValue(listOfReplacements[[k]]);
		   # generic replacement 
		   #(ATTENTION: "*" must be the last <replace> tag in the configuration file)
		   if(value_to_replace == '*'){
		   if(class(shape_file@data[attribute_output_name][[1]]) == 'factor'){
		   levels(shape_file@data[attribute_output_name][[1]])
		   		   [!levels(shape_file@data[attribute_output_name][[1]])
		   		   %in% already_replaced_values] <- new_value; 
		   } else{
	           shape_file@data[attribute_output_name][[1]][!shape_file@data[attribute_output_name][[1]]
		   		   %in% already_replaced_values] <- new_value;
		   }
		   }
		   # replacement of a specific value
		   else{
		   if(class(shape_file@data[attribute_output_name][[1]]) == 'factor'){
		   levels(shape_file@data[attribute_output_name][[1]])
		   		   [levels(shape_file@data[attribute_output_name][[1]]) == 
		   		   value_to_replace] <- new_value; 
		   } else{
		   shape_file@data[attribute_output_name][[1]][shape_file@data[attribute_output_name][[1]]
		   		   %in% value_to_replace] <- new_value;
		}
		}
		print(paste(value_to_replace,'replaced by',new_value));
		# to avoid replacing already replaced values
		already_replaced_values <- c(already_replaced_values,new_value);
	        }
	     }
	     # add this attribute to list of processed atts
	     processed_atts <- c(processed_atts, attribute_output_name);
	     }
	     else{
	     warning(paste('attribute',attribute_input_name,'does not exist in',input_file_name));
	     }
	  }
	  }
	  # removing non required attributes from shapefiles
	 for(att_to_remove in names(shape_file)){
	if(!att_to_remove %in% processed_atts){ # attribute not processed, remove it !
	   shape_file@data[att_to_remove][[1]] <- NULL;
	   print(paste('attribute',att_to_remove,'has been removed.'));
	}
      }
   ######## end of textual features processing ########
   ####################################################
   ########### spatial features processing ############
```

Creating an automatic ID of type integer for all shapefiles, and unifying (merge to become one spatial object) risk and protected areas files. Buildings and urban plan files are also processed here.

```R		
# creating an automatic ID for shapefile objects
shape_file$ID <- 1:length(shape_file); # (<<Generate>>)
output_file_without_ext <- substr(output_file_name,1,str_locate(output_file_name,'.shp')[1,1]-1);
# customized processing of shapefiles
if(output_file_without_ext == 'rpp'){ # unifying rpp polygons (<<Merge>>)
   print('Unifying rpp file');
   unified_rpp <- gBuffer(shape_file, byid=TRUE, width=0)
   unified_rpp = gUnaryUnion(spgeom = unified_rpp);
   shape_file <- SpatialPolygonsDataFrame(unified_rpp, 
      data.frame(ID=1:length(unified_rpp)), match.ID=FALSE);
}
else if(output_file_without_ext == 'spa'){ # unifying spa polygons (<<Merge>>)
   print('Unifying spa file');
   unified_spa <- gBuffer(shape_file, byid=TRUE, width=0)
   unified_spa = gUnaryUnion(spgeom = unified_spa);
   shape_file <- SpatialPolygonsDataFrame(unified_spa, 
      data.frame(ID=1:length(unified_spa)), match.ID=FALSE);
}
else if(output_file_without_ext == 'buildings'){ # filtering residential buildings only
   buildings <- shape_file[shape_file$bld_type == 'Residential',];
}
# keeping the urban plan file for further processing (generate land_use)
else if(output_file_without_ext == 'urban_plan'){ 
   urban_plan <- shape_file;
}
```

Getting the land cover file and generating the rugosity raster grid :

```R 
# keeping the land cover file for further processing (generate rugosity)
else if(output_file_without_ext == 'land_cover'){
   land_cover <- shape_file;
   ######################################################
   # generating the raster file : rugosity.asc
   # (<<Generate Raster>>)
   # and also an empty raster start.asc for LISFLOOD-FP
   ######################################################
   rugosity <- xmlElementsByTagName(el = mapping_node, 'rugosity')[[1]];
   nrows <- as.integer(xmlValue(xmlElementsByTagName(el = rugosity, 'nrows')[[1]]))
   ncols <- as.integer(xmlValue(xmlElementsByTagName(el = rugosity, 'ncols')[[1]]))
   resolution <- as.integer(xmlValue(xmlElementsByTagName(el = rugosity, 'resolution')[[1]]))
   ras <- raster(nrow= nrows, ncol= ncols, crs=projection(land_cover), 
            ext=extent(land_cover), res=resolution)
				
   # {app_name}_start.asc : the start grid (a grid of 0 values) for LISFLOOD
   strt <- rasterize(land_cover, ras, field=0)
   strt[is.na(strt)] <- 0
   start_file_name <- paste(app_name, "_start", sep="");
   writeRaster(strt, paste(output_folder, start_file_name, sep="/"), 
         format = "ascii", overwrite=TRUE);
				
   # the rugosity grid with values of land_cover
   rugo <- rasterize(land_cover, ras, field='ID');
   ids <- as.vector(as.numeric(as.character(land_cover$ID)))
   vals <- as.vector(as.numeric(as.character(land_cover$cover_type)))
   for(i in(1:length(ids))){
      rugo[rugo == ids[i]] <- vals[i]
   }
   # replacing land cover values with manning coefficients()
   mannings <- xmlElementsByTagName(el = rugosity, 'manning');
   for(xman in(1:length(mannings))){
      rugo[rugo == as.double(xmlGetAttr(mannings[[xman]],'value'))] <- 
               as.double(xmlValue(mannings[[xman]]));
   }
   writeRaster(rugo, paste(output_folder,"rugosity",sep="/"), format = "ascii", overwrite=TRUE);
   print(paste('files rugosity.asc and start.asc have been created in',output_folder));
      print('-------------------------');
   }
```

Processing districts files to generate the convex hull and the 100m buffer.

```R 			
   else if(output_file_without_ext == 'districts'){ # selecting active districts only
      active_districts <- xmlElementsByTagName(el = listOfFiles[[i]], 'active-districts');
      listOfActiveDistricts <- xmlElementsByTagName(el = active_districts[[1]], 'district');
      list_dists <- c();
      for(ad in(1:length(listOfActiveDistricts))){
        list_dists <- c(list_dists, xmlValue(listOfActiveDistricts[[ad]]));
      }
      active_shape_file <- shape_file[shape_file$dist_code %in% list_dists,];
				
      ######################################################
      # generating the envelope file : convex_hull.shp (<<Generate Polygon>>)
      # This convex_hull is used to generate the
      #		land_use grid. The final convex_hull used in the 
      #		simulation is generated based on the dem file#
      #		at the end of this script.
      ######################################################
      emprisesp <- as(raster::extent(shape_file@bbox[1,1], shape_file@bbox[1,2],
      shape_file@bbox[2,1], shape_file@bbox[2,2]), "SpatialPolygons");
      proj4string(emprisesp) = shape_file@proj4string;
      convex_hull <- SpatialPolygonsDataFrame(emprisesp, 
            data.frame(ID=1:length(emprisesp)), match.ID=FALSE);
				
      ######################################################
      # generating the buffer file : buffer_in_100m.shp (<<Generate Polygon>>)
      ######################################################
      unified_shape_file = gUnaryUnion(spgeom = active_shape_file);
      buffer_in_100msp <- gBuffer(spgeom = unified_shape_file, width=-100);
      buffer_in_100m <- SpatialPolygonsDataFrame(buffer_in_100msp, 
            data.frame(ID=1:length(buffer_in_100msp)), match.ID=FALSE);
      writeOGR(buffer_in_100m, layer='buffer_in_100m', output_folder, 
                        driver='ESRI Shapefile', overwrite_layer=TRUE);
      print(paste('file buffer_in_100m.shp has been created in',output_folder));
      print('-------------------------');
```

Generating and processing the land use grid.

```R 			
      ######################################################
      # generating the grid file : land_use.shp (<<Generate Grid>>)
      ######################################################
       grid_cell_size <- as.integer(xmlValue(xmlElementsByTagName(el = mapping_node, 'grid-cell-size')[[1]]));
       grid_cell_min_area <- (grid_cell_size * grid_cell_size) / 2;
       print('Generating the grid');
       mygrid <- makegrid(convex_hull, cellsize = grid_cell_size);
       mygridspoints <- SpatialPoints(mygrid, proj4string = CRS(proj4string(convex_hull)));
       mygridspixels <- SpatialPixels(mygridspoints[convex_hull,]);
       mygridspolygons <- as(mygridspixels, 'SpatialPolygons');
       mygridspolygons <- raster::intersect(mygridspolygons, active_shape_file);
       mygridshp <- disaggregate(mygridspolygons);
       mygridspolygons <- as(mygridshp, 'SpatialPolygons');
				
      # generating an ID for each land_use cell
      mygridshp$unit_id <- seq.int(nrow(mygridshp));
      ##### complex function to return neighbouring cells
       get_my_first_father <- function(x){
       if(list_of_my_father[x] == x){	return (x);	}
       else{	return (get_my_first_father(list_of_my_father[x]));	}
      }
      # for each cell, we look for other cells who are supposed to merge with it (children)
      list_of_my_children <- vector("list", length(mygridspolygons));
      list_of_my_father <- seq.int(length(mygridspolygons));
      
       for(ix in(1:length(mygridspolygons))){	# process all land_use cells				
      #for each cell smaller than grid_cell_min_area, 
      #we merge it to its neighbor of the same district
      # grid_cell_min_area = 1/2 of a standard cell (grid_cell_size)
       if(mygridshp@polygons[[ix]]@area < grid_cell_min_area){
       my_district <- mygridshp@data[ix,'dist_code'];
      # all cells of my district
       my_district_cells <- mygridshp[mygridshp@data$dist_code == my_district,];
      # who are my neighbors (list of TRUE/FALSE)
       neighbor_cells <- gTouches(mygridspolygons[ix], my_district_cells, byid=TRUE);
       my_district_cells@data$is_neighbor = as.vector(neighbor_cells);
      # getting my neighbor cells
       my_neighbor_cells <- my_district_cells[my_district_cells@data$is_neighbor == TRUE,];
      # who are not already my children (supposed to be merged with me)
       my_neighbor_cells <- my_neighbor_cells[!my_neighbor_cells$unit_id %in% 
       unlist(lapply(list_of_my_children[[ix]], function(e) e$unit_id)),];
      
      # for each neighbor cell, we calculate the length of the boundaries
       if(length(my_neighbor_cells) > 0){
       line_length <- 0;
       for(lx in(1:length(my_neighbor_cells))){
         my_line <- rgeos::gIntersection(mygridshp[ix,], my_neighbor_cells[lx,], byid = TRUE);
         if(class(my_line) == 'SpatialLines'){
            new_line_length <- SpatialLinesLengths(my_line);
            if(new_line_length > line_length){
               selected_neighbor <- my_neighbor_cells[lx,];
               line_length <- new_line_length;
            }
          }
      }
      # getting the big father = the neighbor cell with the logest boundary
       my_father <- get_my_first_father(selected_neighbor$unit_id);
      # updating hierarchy lists to control who is to be merged with who
       list_of_my_father[ix] <- my_father;
       list_of_my_children[[my_father]] <- c(list_of_my_children[[my_father]], mygridshp[ix,]);
      # if I have children, they also goes to my father (we will be both be merged with my father)
       if(length(list_of_my_children[[mygridshp[ix,]$unit_id]]) > 0){
       list_of_my_children[[my_father]] <- c(list_of_my_children[[my_father]], 
       list_of_my_children[[mygridshp[ix,]$unit_id]]);
       list_of_my_children[mygridshp[ix,]$unit_id] <- list(NULL);
      }
      }					
      }
      }
      # merge appropriate spatial polygons (each cell with its father) (<<Merge>>)
      # to avoid raster::bind NULL issue 
      # (bind throws an error if one of the binded polygonSDF is empty)
       my_new_grid <- mygridshp[1,]; 
       for(ix in(1:length(list_of_my_children))){
       if(length(list_of_my_children[[ix]]) > 0){
       new_polysp <- as(mygridshp[ix,], 'SpatialPolygons');
       for(lx in(1:length(list_of_my_children[[ix]]))){
       new_polysp <- gUnaryUnion(spgeom=union(new_polysp,list_of_my_children[[ix]][[lx]]));
      }
       new_polyspdf <- SpatialPolygonsDataFrame(new_polysp, mygridshp[ix,]@data, match.ID=FALSE);
       my_new_grid <- raster::bind(my_new_grid, new_polyspdf);	
      }
       else if(mygridshp@polygons[[ix]]@area >= grid_cell_min_area){
       my_new_grid <- raster::bind(my_new_grid, mygridshp[ix,]);
      }
      }
      # to avoid raster::bind NULL issue // deleting the first (dummy) SDF
      mygridshp <- my_new_grid[-1,]; 
       mygridspolygons <- as(mygridshp, 'SpatialPolygons');
      
      # recreating unit_code (Natural, Urban, ...) for new cells (<<Intersect>>)
      #  N = 1, U = 2, AU = 4, A = 5, Us = 6, AUs = 7
       mygridshp$unit_code <- rep(0,nrow(mygridshp));
       mygridshp$unit_intersec <- rep(0,nrow(mygridshp));
       pluspolygons <- as(urban_plan, 'SpatialPolygons');
       for(ix in(1:length(pluspolygons))){
       ppoly <- gBuffer(pluspolygons[ix], byid=TRUE, width=0)
       # my cells intersecting with each PLU polygon
       my_cells <- raster::intersect(mygridshp, ppoly) 
       if (!is.null(my_cells)) {
       for(dx in(1:length(my_cells))){
       # intersecting area between the cell and the polygon
       intersec_area <- area(my_cells[dx,])
       # if the current cells intersects more with another
       if(intersec_area > my_cells[dx,]$unit_intersec){ 
       # then update its unit_code (<<Topology>>)
        mygridshp@data[mygridshp@data$unit_id == my_cells[dx,]$unit_id,
                      'unit_intersec'] <- intersec_area;
        mygridshp@data[mygridshp@data$unit_id == my_cells[dx,]$unit_id, 
                     'unit_code'] <- urban_plan[ix,]$unit_code;
       }
       }
       }
       }
       # unit_pop (calculating each cell population) (<<Aggregate>>)
        mygridshp$unit_pop <- rep(0,nrow(mygridshp));
        for(indx in(1:length(active_shape_file))){
        dist_gridshp <- raster::intersect(mygridshp, active_shape_file[indx,]);
        dist_blds <- raster::intersect(buildings, active_shape_file[indx,]);
        if(!is.null(dist_blds)){
        dist_total_area <- sum(area(dist_blds));
        dist_population <- as.integer(active_shape_file[indx,]$dist_pop);
        dist_gridshp_polys <- as(dist_gridshp, 'SpatialPolygons');
        for(ix in(1:length(dist_gridshp_polys))){
        cell_blds <- raster::intersect(dist_gridshp_polys[ix], dist_blds);
        if(!is.null(cell_blds) && length(cell_blds) > 0){
        cell_total_area <- sum(area(cell_blds));
        mygridshp@data[mygridshp@data$unit_id == dist_gridshp[ix,]$unit_id, 
                     'unit_pop'] <- (cell_total_area / dist_total_area) * dist_population;
       }
       }
       }
       }
       # renaming and cleaning land_use attributes
        mygridshp@data$ID <- mygridshp@data$unit_id;
        mygridshp@data$unit_pop <- as.double(mygridshp@data$unit_pop);
        mygridshp@data$unit_code <- as.integer(mygridshp@data$unit_code);
        processed_atts <- c('ID','unit_code','dist_code','unit_pop');
        for(att_to_remove in names(mygridshp)){
        if(!att_to_remove %in% processed_atts){
        mygridshp@data[att_to_remove][[1]] <- NULL;
       }
       }
       # saving the grid to the shapefile
        writeOGR(mygridshp, layer='land_use', output_folder, driver='ESRI Shapefile', overwrite_layer=TRUE);
        print(paste('file land_use.shp has been created in',output_folder));
        print('-------------------------');
       }

       # saving the shape file
        writeOGR(shape_file, layer=output_file_without_ext, output_folder, 
               driver='ESRI Shapefile', layer_options='RESIZE=YES', overwrite_layer=TRUE);
        print(paste('file',output_file_name,'has been created in',output_folder));
        print('-------------------------');
       }
```
Copying the dem file and generating the convex hull so save.
```R
       #############################
       # the file is an ascii file #
       #############################
        else if(grepl('.asc', input_file_name)){ # (<<Rename>>)
        print(paste(input_file_name,'..... OK (asc file)'));
        file.copy(paste(input_folder, input_file_name, sep='/'),
                paste(output_folder, output_file_name, sep='/'), overwrite=TRUE);
        print(paste(output_file_name,'has been created in',output_folder));
        print('-------------------------');
       # creating the convex_hull as the extent of the dem file
        if (output_file_name == "dem.asc") {
        emprisesp <- as(raster::extent(raster(paste(output_folder,
              "dem.asc", sep='/'))), "SpatialPolygons");
        proj4string(emprisesp) <- CRS('+init=epsg:2154');
       # fenerating and saving the convex_hull shapefile 
        convex_hull <- SpatialPolygonsDataFrame(emprisesp, 
                data.frame(ID=1:length(emprisesp)), match.ID=FALSE);
        writeOGR(convex_hull, layer='convex_hull', output_folder,
                driver='ESRI Shapefile', overwrite_layer=TRUE);
        print(paste('file convex_hull.shp has been created in',output_folder));
        print('-------------------------');
       }
       }
       }else{ # the file does not exist in input_files folder
        warning(paste(input_file_name, '..... not found'));
  }
}
```

### LISFLOOD files
The following configuration and script files are used to generate the "bci" file that we get from the characteristics (boundaries) of the convex hull and districts of the study area.

![Capture](https://user-images.githubusercontent.com/15381143/80583784-f6073a00-8a10-11ea-9bbc-2b7e327e4143.png)

The configuration file specifies the required parameters to run the automatic generation:
* **app-name**: application name, which will be used to name the points.
* **inputs-files**: the folder containing the convex hull and district files.
* **direction**: the side where the segments will be located (W, E, N or S).
* **segments** : the number of segments in each side (direction).

```XML
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<convex-hull-to-bci>

<app-name>rochefort</app-name>
<input-files>rochefort_output_files</input-files>

<direction>W</direction>
<segments>4</segments>
<direction>S</direction>
<segments>1</segments>

</convex-hull-to-bci>
```

This configuration file is used by the following R script to extract boundaries and build segments:

```R
#############################################################################
# R script for generating the bci file for the LISFLOOD model.   	    #
# @Authors: Ahmed Laatabi       					    #
# @Description: this script generates the bci file for Lisflood model	    #
# by reading the convex_hull and districts shapefiles and parameters from   #
# the XML input configuration file.                                         #
#############################################################################
library('XML')
library('methods')
library('rgdal')
library('rgeos')
library('sp')
library('stringr')

# reading the configuration file
config_file <- xmlTreeParse(file = 'convex_hull_to_bci.xml', useInternalNodes = TRUE);
config_node <- xmlRoot(config_file);

# reading processed input files
input_folder <- xmlValue(xmlElementsByTagName(el = config_node, 'input-files')[[1]]);
if(!file.exists(input_folder)){
	stop(paste(input_folder,': input files folder does not exist!'));
}

# reading parameters : the number and the direction of BCI segments
app_name <- xmlValue(xmlElementsByTagName(el = config_node, 'app-name')[[1]]);
lista <- xmlElementsByTagName(el = config_node, 'direction');
directions <- c(xmlValue(lista[[1]]), xmlValue(lista[[2]]));
lista <- xmlElementsByTagName(el = config_node, 'segments');
my_segments <- as.integer(c(xmlValue(lista[[1]]), xmlValue(lista[[2]])));

# shapefiles 
convex_hull <- readOGR(dsn = input_folder, layer = 'convex_hull', verbose=FALSE);
districts <- readOGR(dsn = input_folder, layer = 'districts', verbose=FALSE);

# getting the boundaries of the convex hull
bounds <- convex_hull@bbox;

if (directions[1] == 'E'){ # if east
   my_bound1 <- c(bounds[1,2],bounds[2,1]);
   my_bound2 <- c(bounds[1,2],bounds[2,2]);
   if (directions[2] == 'S'){ # if south
      my_bound3 <- c(bounds[1,1],bounds[2,1]);
   } else{ # if north
      my_bound3 <- c(bounds[1,1],bounds[2,2]);
   }
} else{ # if west
   my_bound1 <- c(bounds[1,1],bounds[2,1]);
   my_bound2 <- c(bounds[1,1],bounds[2,2]);
   if (directions[2] == 'S'){ # south
      my_bound3 <- c(bounds[1,2],bounds[2,1]);
   } else{ # north
      my_bound3 <- c(bounds[1,2],bounds[2,2]);
   }
}

# a matrix of the four bounds
coords <- matrix(c(my_bound1,my_bound2,my_bound3,my_bound1), ncol = 2, byrow=TRUE);
# a spatial polygon of the four bounds
spoly <- SpatialPolygons(list(Polygons(list(Polygon(coords)), ID = "a")), proj4string= CRS(proj4string(convex_hull)));
my_shapes <- disaggregate (raster::intersect(spoly, convex_hull - districts));
my_shp <- my_shapes[1,];

for (ix in (2:length(my_shapes))){
   if(my_shapes@polygons[[ix]]@area > my_shp@polygons[[1]]@area){
      my_shp <- my_shapes[ix,];
   }
}

bounds <- my_shp@bbox;
xinterv <- (bounds[1,2] - bounds[1,1]) / my_segments[2]; # S or N
yinterv <- (bounds[2,2] - bounds[2,1]) / my_segments[1]; # E or W

str_to_save <- "";
bnd <- bounds[2,2];
for (ix in(1:my_segments[1])){
   str_to_save <- paste(str_to_save, directions[1], '\t\t', as.integer(bnd),
         '\t\t', as.integer(bnd - yinterv), '\t\tHVAR', '\t\t', directions[1] , '_',
            app_name, ix, '\n', sep='');
   bnd <- bnd - yinterv;
}
bnd <- bounds[1,2];
for (ix in(1:my_segments[2])){
   str_to_save <- paste(str_to_save, directions[2], '\t\t', as.integer(bnd),
         '\t\t', as.integer(bnd - xinterv), '\t\tHVAR', '\t\t', directions[2] ,
         '_', app_name, ix, '\n', sep=''); 
   bnd <- bnd - xinterv;
}

writeLines(str_to_save, paste(app_name,".bci",sep=''));
```

## Download
Download and remove ".txt" extensions:

[mapping_rochefort.xml.txt](https://github.com/LittoSim/LittoSim_model/files/4553007/mapping_rochefort.xml.txt)

[LittoGen-Data.R.txt](https://github.com/LittoSim/LittoSim_model/files/4553006/LittoGen-Data.R.txt)

[convex_hull_to_bci.xml.txt](https://github.com/LittoSim/LittoSim_model/files/4553015/convex_hull_to_bci.xml.txt)

[Convex_hull-to-Lisflood_bci.R.txt](https://github.com/LittoSim/LittoSim_model/files/4553011/Convex_hull-to-Lisflood_bci.R.txt)

Resulted files can be consulted in the project repository : https://github.com/LittoSim/LittoSim_model/tree/LittoDev/includes
