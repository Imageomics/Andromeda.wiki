# Getting Started

## All you need to work with Andromeda is...
- An internet browser (this can be to access [our running instance](https://huggingface.co/spaces/imageomics/Andromeda) or to run your own: as explained [here](https://github.com/Imageomics/Andromeda/blob/main/README.md#development) or using the [Docker Container](https://github.com/Imageomics/Andromeda/pkgs/container/andromeda)).
- A CSV with continuous, quantitative data, and at least one column with values unique across the dataset (this will be the label for the points).
  - Note that non-numeric columns (other than label and URL values) will be dropped.
- [optional] URLs for all images identified in the CSV to display images next to the labels.

Sample CSVs are available under the [`datasets/`](https://github.com/Imageomics/Andromeda/tree/main/datasets) directory. Alternatively, a CSV can be retrieved from the "Fetch Data" Tab using an iNaturalist username with public observations. This also allows for direct integration of [`latloncover`](https://github.com/Imageomics/LatLonCover), which can be used to add landcover information to any CSV with columns indicating latitude and longitude of observations.

<img width="725" alt="latLonCover_cropped" src="https://github.com/Imageomics/Andromeda/assets/38985481/27a3d231-de89-4201-adfc-e578ca05f471">


## Interacting with Andromeda UI:
- Navigate to the Andromeda instance.
- Click “Choose File”, select your CSV, then click “Upload CSV”: 
<img width="573" alt="androm20Website_cropped" src="https://github.com/Imageomics/Andromeda/assets/38985481/f4c5d9c9-8abf-432e-b585-01e3c5717360">

- Select the desired columns, then click “Visualize Data”.
<img width="602" alt="androm20Input_cropped" src="https://github.com/Imageomics/Andromeda/assets/38985481/df009c5a-7dd6-4ae0-a1d0-d66ac18cd1b6">

- This will produce the following visualization using the sample dataset [cartoonAnimals/Animal_Data_TaylorEtal.csv](https://github.com/Imageomics/Andromeda/blob/main/datasets/cartoonAnimals/Animal_Data_TaylorEtal.csv).
<img width="926" alt="androm20WithImages_cropped" src="https://github.com/Imageomics/Andromeda/assets/38985481/7e9b477f-cc58-46a4-887a-9a25a1b9f01a">

- Explore your data: regroup points or adjust the sliders to see how it impacts the projection. Be sure to select "Apply Moved Observations" or "Apply Slider Weights", respectively, to apply the adjustments to the entire dataset.


<p align="middle"> 
<img width="45%" alt="Screenshot_andromeda_selections" src="https://github.com/Imageomics/Andromeda/assets/38985481/a5f09050-dcdd-4843-b090-c649ec47232b"> 
<img width="45%" alt="Screenshot_moved_observ_applied" src="https://github.com/Imageomics/Andromeda/assets/38985481/8cdb1437-84ce-41eb-8398-39ea457aba30" 
</p>

_Moving observations (left), then applying those adjustments to the weights (right). Selecting "Apply Slider Weights" will re-arrange the points based on the displayed weights._
