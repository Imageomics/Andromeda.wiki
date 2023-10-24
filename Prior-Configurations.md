This page details our previous deployment configurations and provides some guidance or direction for admins interested in alternate deployment strategies.

The Dockerfile and docker-compose.yml used previously can be found in [this commit](https://github.com/Imageomics/Andromeda/tree/c5e6cd6e49a4b8b26eb529f56a283702fe78aba4) and are adaptable to your use-case.

## Prior Versions

* [QUEST 2023](https://github.com/Imageomics/Andromeda/tree/1.0.0):
> The first release of this Andromeda package, it was designed for the 2023 iteration of the [QUEST program](https://teacherprep.princeton.edu/quest2023) at Princeton University. This release did contain both the multidimensional scaling Andromeda visualization, along with the iNaturalist data fetching feature, though the data fetch was specific to the Princeton, NJ area due to our need to pre-establish the satellite RGB information and the land cover data. 
> * The [satellite RGB data](https://github.com/Imageomics/Andromeda/blob/1.0.0/datasets/satelliteData/satRgbFinal4.csv) came from satellite images centered at locations at which the QUEST team were expected to photograph, on which an R program was run to cluster the RGB of these satellite images, then summarize the clusters. This summary is what was used for the dataset.
> * The [landcover data](https://github.com/Imageomics/Andromeda/blob/1.0.0/datasets/satelliteData/landcover-nj-2023.csv) made use of landcover classifications provided by the NJDEP Bureau of GIS ([full source info](https://github.com/Imageomics/Andromeda/blob/1.0.0/datasets/data_retrieval/README.md#referencessource-information)) on ArcGIS. This data was pulled and processed from ArcGIS using their API (see description in [data retrieval](https://github.com/Imageomics/Andromeda/blob/1.0.0/datasets/data_retrieval/README.md)), which did not provide a sufficiently consistent connection to access in real-time. This data gathering step was later replaced with the [latlonCover](https://github.com/Imageomics/LatLonCover) package that utilizes [CropScape](https://nassgeodata.gmu.edu/CropScape) data which can be pulled and processed in real-time.
>     * Both of these tools follow the same principle of taking both a small and big area around the given coordinate point (latitude, longitude) and determining the percentage of each type of landcover within the selected areas, as depicted below.
>
> | ![center_tiles](https://github.com/Imageomics/Andromeda/assets/38985481/219441d1-e280-4ee4-960e-577a46a3473f)|
> | :--: |
> | The large gray box depicts the satellite image coverage. The small blue box has 1/2-mi side-lengths, while the larger purple box has 1-mi side-lengths (latlonCover uses 2-mi side-lengths for its larger boxes). |
> | **Credit/Disclaimer:** This map was developed using New Jersey Department of Environmental Protection Geographic Information System digital data, but this secondary product has not been verified by NJDEP and is not state-authorized or endorsed. |
> | _Powered by Esri_ |
> | **Source:** Esri, NASA, NGA, USGS, FEMA; New Jersey Office of GIS, Esri, HERE, Garmin, SafeGraph, GeoTechnologies, Inc, MÈTI/NASA, USGS, EPA, NPS, US Census Bureau, USDA; Ni Department of Environmental Protection (NJDEP), Division of Information Technology (DOIT), Bureau of Geographic Information System (BGiS) |