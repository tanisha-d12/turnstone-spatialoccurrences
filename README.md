# **Project Description**

This project's main goal is to perform ecological spatial analysis and visualization using python. For this I have specifically used a Near Threatened Species marked as per the IUCN Red list category called the Ruddy Turnstone: _Arenaria interpres_ found along the coasts of India. Over the past few years there has been a steady decline in shorebirds in India due to various anthropogenic reasons. Some of the important papers highlighting this issue have been cited on this page. This project looks at the changes in the turnstone's spatial occurrence points in two seperate years.  

There are two ways discussed in this project to map the occurrences of bird species. I have mentioned both the procedures as Part 1 and Part 2. Part 1 explores how to directly download the bird occurrence data from eBird database, and Part 2 explores how to use GBIF to extract data directly from the platform without downloading data for a particular species. This code can be used for conservation initiatives using citizen science data.

# **Part 1: Using eBird data**

[eBird](https://ebird.org/explore?continue) is one of the major platforms which stores data recorded manually. The database is vastly used for ecological studies such as understanding migratory patterns of birds. If you have an active eBird account (which I highly encourage you to make), you can access the basic eBird database called [EBD](https://ebird.org/about/download-ebird-data-products). Here, you need to place a request for the dataset you want and filter which species, time range, and locality you want to look at. You should get the data in 1-2 days' time, depending on the size.

Once you get the data on your email id, you can download the zip file. Here, the data will be in .txt format. Please load the data on excel and save the workbook in .csv format. CSVs are the most widely used files for data analysis especially while working with lat long based data.

# **Part 2: Using GBIF**

[GBIF](https://www.gbif.org/) stands for the Global Biodiversity Information Facility. Like eBird, it stores data of various species which have been recorded manually. However, GBIF stores data from various platforms such as iNat as well. Currently, GBIF also provides a python package called `pygbif` which allows us to directly call and use any species data.
You can learn more about the GBIF platform and how to use data from it here: [Data Use GBIF](https://techdocs.gbif.org/en/data-use)

# **Results**

The output is an interactive map showing the various occurrence points recorded by humans. Thus, it is important to note that these points are all manually and are subject to error. This project is just a way to understand how we can use python to create basic maps to show ecological vector data.

<img width="630" height="400" alt="Screenshot (3)" src="https://github.com/user-attachments/assets/77ee6081-89f1-4855-9ce7-c27e4a6e3717" />


# **Acknowledgements**

### This project uses: 

1. `pandas` and `geopandas` : distributed under 3-Clause BSD License
2. `folium` and `pygbif` : distributed under MIT License


I would sincerely like to thank Ujaval Gandhi and the Spatial Thoughts team for their [Python Foundation Courses for Spatial Analysis](https://spatialthoughts.com/courses/python-foundation-for-spatial-analysis/). All of the coursework and learning material used for this project has been through the foundational course with some modules taken up from the [Mapping and Data Visualization in Python course]((https://spatialthoughts.com/courses/python-dataviz/))

# **Citations**

1. eBird Basic Dataset. Version: EBD_relNov-2026. Cornell Lab of Ornithology, Ithaca, New York. Nov 2026.
2. Cornell Lab of Ornithology. Ruddy Turnstone (Arenaria interpres). eBird. [https://ebird.org/species/rudtur](https://ebird.org/species/rudtur)
3. GBIF.org (Accessed 29 November 2026). Occurrence records for Ruddy Turnstone (_Arenaria interpres_) retrieved via the GBIF API using `pygbif`. https://gbif.org
4. BirdLife International. (2024). Arenaria interpres (Ruddy Turnstone). The IUCN Red List of Threatened Species 2024. [https://www.iucnredlist.org/species/22693336/254413189](https://www.iucnredlist.org/species/22693336/254413189)
5. Aarif, K.M, Rubeena, K.A, Nefla, A., Musilova, Z., Petr, M., & Muzaffar Sabir, B. (2025). Bio-concentration of hazardous metals in migrant shorebirds in a key conservation reserve and adjoining areas on the west coast of India. Ecotoxicology and Environmental Safety, 289, 117690. [https://doi.org/10.1016/j.ecoenv.2025.117690 ](https://doi.org/10.1016/j.ecoenv.2025.117690)
6. Rashiba, A. P., Jishnu, K., Byju, H., Shifa, C. T., Anand, J., Vichithra, K., Xu, Y., Nefla, A., Muzaffar, S. Bin, Aarif, K. M., & Rubeena, K. A. (2022). The paradox of shorebird diversity and abundance in the west coast and East Coast of India: A comparative analysis. Diversity, 14(10), 885. [https://doi.org/10.3390/d14100885](https://doi.org/10.3390/d14100885?urlappend=%3Futm_source%3Dresearchgate.net%26utm_medium%3Darticle)

# **License Used**

This project is licensed under MIT License. 

Some code debugging support was provided by AI, however, all the logic, flow, and outputs have been reviewed and worked on manually. 
