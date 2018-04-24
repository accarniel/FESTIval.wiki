# Documentation of the Default Datasets of FESTIval

FESTIval provides datasets to aid in the definition of empirical experiments for evaluating spatial indices. These datasets are classified in two types: 

* **datasets to be indexed:** these datasets are based on real geographic data extracted from [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Main_Page). They are related to Brazil and their descriptions and links to access them are available can be found below.
* **datasets to form spatial queries:** the goal of these datasets is to provide search objects for the definition of spatial queries (e.g., point queries, range queries). Here, we also provide the algorithms employed for generating these search objects, which are not only randomly generated but also possibly correlated to a dataset.

These datasets have been used by us in our experiments. The research papers resulting from our experiments can be accessed [here](https://github.com/accarniel/FESTIval/wiki/Publications).

## Citing the Datasets

They are specified here (please cite this paper if you use one or more dataset):

* [Carniel, A. C.; Ciferri, R. R.; Ciferri, C. D. A. Spatial Datasets for Conducting Experimental Evaluations of Spatial Indices. In Proceedings of the 32nd Brazilian Symposium on Databases (SBBD) - Workshop Dataset Showcase, p. 286-295, 2017.](https://www.researchgate.net/publication/320270968_Spatial_Datasets_for_Conducting_Experimental_Evaluations_of_Spatial_Indices)

## Datasets to be indexed

The majority of these datasets are extracted from the [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Main_Page) by using the tool [Osm2pgsql](https://wiki.openstreetmap.org/wiki/Osm2pgsql). After extracting the data, they are specifically handled to form tables with specific characteristics and contexts. In addition, we also provide some datasets extracted from [IBGE (in portuguese)](https://downloads.ibge.gov.br), which is the official agency responsible for collection of statistical, geographic, cartographic, geodetic and environmental information in Brazil. 

We shortly describe the datasets that can be indexed as follows:

| Dataset (name of the relational table) | Short Description | Download Link |
|---|---|---|
| _brazil_buildings2016_ | Extracted from the OpenStreeMap in May 2016 by using the osm2pgsql version 0.91. It stores the buildings of Brazil, such as universities, hotels, schools, warehouses, stadiums, houses, churches, etc. They are represented by 534,926 regions. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIakM2cmdNdURaakE/view?usp=sharing) |
| _brazil_buildings2017_ | Extracted from the OpenStreeMap in January 2017 by using the osm2pgsql version 0.91. It stores the buildings of Brazil, such as universities, hotels, schools, warehouses, stadiums, houses, churches, etc. They are represented by 1,486,557 regions. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIbUxrMnpkNFZiS3c/view?usp=sharing) |
| _brazil_buildings2017_v2_ | Extracted from the OpenStreeMap in January 2017. But, differently from brazil_buildings2017, it was extracted by using the osm2pgsql version 0.93. It stores the buildings of Brazil, such as universities, hotels, schools, warehouses, stadiums, houses, churches, etc. They are represented by 1,485,866 regions. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIRy03QjY5Y1Qxd2M/view?usp=sharing) |
| _brazil_highways2017_ | Extracted from the OpenStreeMap in January 2017 by using the osm2pgsql version 0.93. It stores the highways of Brazil, such as roads, footpaths, streets, cycleways, raceways, etc. They are represented by 2,644,432 lines. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIZTdkRUdRaDJ5aEE/view?usp=sharing) |
| _brazil_points2017_ | Extracted from the OpenStreeMap in January 2017 by using the osm2pgsql version 0.93. It stores the locations of Brazil represented by points, such as toilets, telephones, banks, hydrants, etc. They are represented by 770,842 points. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIYWNuVDlOUDNmZ3M/view?usp=sharing) |
| _brazil2017_ | Extracted from the OpenStreeMap in January 2017 by using the osm2pgsql version 0.93. It stores the union among all the regions, lines, and points that represent a spatial phenomena, event, man-made artifacts of Brazil. Number of spatial objects: 5,577,373. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIbFU0TXlnY2Z2YWs/view?usp=sharing) |
| _brazil_cities_ | It stores the cities of Brazil in 2012. They are represented by 5,512 regions. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIRUZtWldfRmVINVU/view?usp=sharing) |
| _brazil_states_ | It stores the states of Brazil in 2012. They are represented by 27 regions. | [zip file](https://drive.google.com/file/d/0B21JLEXRKKoIQzAwLU1fTzZUWEk/view?usp=sharing) |
