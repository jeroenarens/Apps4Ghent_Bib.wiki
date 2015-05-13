
# Input, original data files

Our original input files are povided in the folder _original_data_:
* beschrijvingPIPE-utf8.csv (the original had an exotic encoding format originating from an excel export)
* bibliotheekuitleningen.csv
* exemplaren.csv
* leners.csv
* ontleningen1996.csv
* ontleningen1997.csv
* ontleningen1998.csv
* ontleningen1999.csv
* ontleningen2000.csv
* ontleningen2001.csv
* ontleningen2002.csv
* ontleningen2003.csv
* ontleningen2004.csv
* ontleningen2005.csv
* ontleningen2006.csv
* ontleningen2007.csv
* ontleningen2008.csv
* ontleningen2009.csv
* ontleningen2010.csv
* ontleningen2011.csv
* ontleningen2012.csv
* ontleningen2013.csv
* ontleningen2014.csv
* openbeschrijving.csv
* reservations.csv
* sectors_area_population.txt
* verwijderdeexemplaren.csv
* wijken.csv

#Summary of the process in R
For the commands in R and how to run a script I refer to [R project](http://www.r-project.org/) or a visual tool like [RStudio](http://www.rstudio.com/).

The script, _bibdataclean.R_, is well documented, there's comments for all used commands.<br />
In the initial phase we load  and combine all necessary .csv files into dataframes and format the column headers by using the dimension (class) they belong to(e.g. Boek.BBnr). Second, we remove dangling foreign keys and duplicate rows from the dataframes by using their respective primary key. In the last phase we double check all constraints to import in the database. Namely unique primary keys and no dangling foreign keys. In the end we save all dataframes in their corresponding .csv files (reflecting the database tables).

# The resulting Table scheme

The output .csv files are saved in folder _cleaned_data_<br />

**Name: Boeken**
Primary Key: Boek.BBnr<br />
Foreign Keys: /<br />
Filename: boeken.csv<br />

**Name: Exemplaren**
Primary Key: Exemplaren.id<br />
Foreign Keys: Boek.BBnr<br />
Filename: exemplaren.csv<br />

**Name: Leners**
Primary Key: Leners.id<br />
Foreign Keys: wijk.cartodb_id<br />
Filename: leners.csv<br />

**Name: Ontleningen**
Primary Key: Ontlening.id<br />
Foreign Keys: Leners.id, Exemplaren.id<br />
Filename: ontleningen.csv<br />

**Name: Wijken**
Primary Key: wijken.cartodb_id<br />
Foreign Keys: /<br />
Filename: wijken.csv<br />