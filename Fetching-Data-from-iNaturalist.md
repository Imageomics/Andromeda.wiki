# Fetch image data interface

Navigate to [Andromeda App](https://huggingface.co/spaces/imageomics/Andromeda); a CSV can be retrieved from the "Fetch image data" Tab using an iNaturalist username with public observations.

<img width="725" alt="Fetch image data tab" src="https://github.com/Imageomics/Andromeda/assets/38985481/27a3d231-de89-4201-adfc-e578ca05f471">

Input the iNaturalist username and select "Add Landcover Satellite Data" to add landcover information to the CSV based on the latitude and longitude of observations (this utilizes the [`latloncover`](https://github.com/Imageomics/LatLonCover) package).
Then select "Fetch Observations" when it's done loading.

<img width="725" alt="filled-in fetch image data" src="https://github.com/user-attachments/assets/838c079a-ade5-4b27-a175-1f3283d75543">

This will produce a sample of the first 6 observations while it fetches and calculates the remainder (the time estimate is based on the number of observations to process). The Generating CSV button will change to “Download CSV” when it’s done processing and ready for download.

<img width="725" alt="sample of first 6 observations (images & lat/lon)" src="https://github.com/user-attachments/assets/7058e638-ef5b-439e-be97-1c44ec103cce">

The columns `A_small`, `B_small`, etc. indicate the percentage of that type of land cover in a box with ½-mile sides centered at the latitude and longitude of the observation, while the corresponding `A_big`, `B_big` are for a box with 2-mile side lengths. See the `latlonCover` [data dictionary](https://github.com/Imageomics/LatLonCover/blob/main/outputDataDictionary.txt) for land cover type definitions; they are sourced from CropScape ([their categories](https://github.com/Imageomics/LatLonCover?tab=readme-ov-file#cropscape-cdl-category-codes) were grouped into those defined in the [data dictionary](https://github.com/Imageomics/LatLonCover/blob/main/outputDataDictionary.txt)).

<img width="725" alt="sample of first 6 observations (land coverage percentages)" src="https://github.com/user-attachments/assets/a7390600-4909-42ed-9c27-eed7b56d3989">

This CSV can be input to [Andromeda](https://huggingface.co/spaces/imageomics/Andromeda) (see instructions [here](https://github.com/Imageomics/Andromeda/wiki/Analysis-with-Andromeda)):

> Select desired columns for analysis (only numeric columns with at least two unique values will be displayed). The CSV from the “Fetch image data”  has the following optional columns (note: Seconds are calculated from midnight, so this gives an idea for time of day). These columns are all that is used to determine the projections, but you can add your own quantitative data to the CSVs after download to explore other relationships with Andromeda. This one will just look at land cover type percentages and the seconds values.

<img width="725" alt="sample of optional columns to select" src="https://github.com/user-attachments/assets/27336efc-7f98-4432-8e25-82fa0d129d21">
