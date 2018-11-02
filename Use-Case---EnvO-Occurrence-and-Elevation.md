# Abstract
Environmental data (e.g., elevations) + Environmental Ontology + occurrence data (e.g., habitat, lat, lng, remarks, notes, dynamic properties). In order to do geospatial analysis, we need a way to . . . . 

Originally looking for data to put in to Traitbank. Talked w/ geo-focused colleagues, got suggestions with how to get spatial data.

This use case is about linking organisms to environmental data via their geo-located observations.

# Points of contact

Anne Thessen 
Oregon State University / Ontology folks like Mellissa Haendel, Chris Mungall / GUODA / Pier Buttiligi

# Goal
linking organisms to environmental data via their geo-located observations

# Summary
Liz studies rodents. For the vast majority of species, no one has done any experiments to define the range of environmental paramenters within which they survive. To do this for every species is too much, so she would like to try to compile these data from observations in nature. She uses GUODA to gather all observations of rodents from GBIF and then uses the geo-coordinates associated with those observations to pull environmental data from NOAA NCEI. She writes code in a jupyter notebook to bring the data together and calculate the parameter ranges. Liz uses the notebook to publish her findings.

# Actors
Liz - scientist

# Preconditions
* GUODA contains GBIF
* GUODA contains NCEI's elevation and precipitation datasets.  
* NCEI is queriable in GUODA
* There is a way for Liz to access GUODA via her own jupyter notebook
* Liz knows how to code and use GUODA

# Postconditions
* The jupyter notebook is available to reviewers and other scientists
* There is a zenodo doi or some other citation method

# Triggers
* Some sort of API call to get the GBIF and NCEI data
* Some sort of process to initialize the jupyter notebook

# Normal Flow
* Liz starts a jupyter notebook
* Liz triggers an API call to retrive all rodent GBIF data
* Liz triggers an API call using the rodent data to query the NCEI data
* Liz performs a data quality check/filter in the jupyter notebook
* Liz writes code to perform the desired calculation
* Liz exports the results in a desired format

# Alternate Flows
* Any error in GUODA results in an informative error message
* The query is rewritten in the jupyter notebook and started again with different parameters

# Exception Flows


# Notes