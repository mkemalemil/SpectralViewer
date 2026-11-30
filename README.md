[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17703128.svg)](https://doi.org/10.5281/zenodo.17703128)

# SpectralViewer
SpectralViewer is an interactive web application for visualizing imaging spectroscopy data and reference spectral libraries.

Current deployment: https://www.esrs.wmich.edu/webmap/SpectralViewer/

A permanent, citable DOI is available through Zenodo: [10.5281/zenodo.17703128](https://doi.org/10.5281/zenodo.17703128)

This work was supported by NASA under Award No. 80NSSC24K0863.

# Tutorial 

([Download the tutorial as an HTML file](https://github.com/user-attachments/files/35647079/SpectralViewer-Tutorial-compressed.html))

This tutorial walks through extracting a spectrum, comparing it with reference spectra, exploring spectra from multiple locations and sensors, drawing a mineral abundance transect, and exporting results.

## Before you start

- Open the app in a desktop or laptop browser and locate the map and the Spectral Plot panel.
- Choose an area of interest on the map. A location must be covered by the selected sensor's data to produce a result.
- Allow time for data requests to finish. Some scene and spectral queries can take longer than others.

![Overview of the map, layers, and Spectral Plot panel](GIFs/1_layers_maps.gif)

## 1. Choose a map, sensor, and mosaic

1. Use the map view switcher in the bottom-left corner of the map to choose **EMIT** or **AVIRIS-5/Tanager (Demo)**.
2. In the Spectral Plot panel, open the **Sensor** menu and select one or more available sensors.
3. For a single sensor, choose an available **Mosaic** mode:
   - **Scene-based** lets you review and select an individual acquisition.
   - **Best-available-pixel** (BAP, also called **Aggregated**) uses a composite of preselected pixels and does not require scene selection.
4. Pan and zoom to a location you want to explore.

When multiple sensors are selected, the app processes them one at a time using each sensor's default mosaic mode. A scene-based sensor presents its own scene selector. Available modes vary by sensor: currently, BAP is available for EMIT, and scene-based mode is available for the AVIRIS-5 and Tanager demos.

![Choosing a sensor and mosaic](GIFs/2_sensor_mosaic_selection.gif)

## 2. Extract a spectrum

1. Click the location of interest on the map.
2. If using a scene-based mosaic, review the available scenes and select the acquisition you want to extract. For a best-available-pixel mosaic, extraction starts automatically.
3. Wait for the results to load. The panel displays the image reflectance spectrum, detected minerals, diagnostic features, and abundance estimates when available.
4. Click another location to add another result to your location history.

For EMIT, if L2 reflectance is unavailable from the ESRS-hosted image services, the app can automatically stream EMIT L3 reflectance from LP DAAC as a fallback.

![Extracting a spectrum](GIFs/3_extract_spectra.gif)

## 3. Explore the results

- **Reflectance plot:** Compare the observed image spectrum with available library spectra. Reflectance describes the fraction of incoming light reflected at each wavelength.
- **Continuum-removed plot:** Inspect absorption features after the spectral continuum is removed. This view makes diagnostic features easier to compare.
- **Detected minerals:** Review available Group 1 and Group 2 detections alongside their reference spectra and diagnostic features.
- **Diagnostic features:** Click a feature name to hide or restore its plot markers and continuum-removed traces.
- **Abundance:** Review available estimates in the abundance charts.

![Exploring spectra and results](GIFs/4_explore_spectra.gif)

## 4. Add reference spectra

1. In the results panel, click **Add Reference Spectra**.
2. Choose **EMIT Library** or **Full Tetracorder** under **Library Source**.
3. Search for a mineral or material by mineral name, Tetracorder name, or spectral library name and select the entries you want to compare. You can add multiple reference spectra at a time.
4. Click **Add Selected** to add the selected spectra to the plot.
5. Compare their shapes and diagnostic absorption features with the observed spectrum.

![Adding reference spectra](GIFs/5_add_reference_spectra.gif)

## 5. Compare image spectra

1. Extract spectra for the locations, sensors, or scenes you want to compare.
2. Click **Compare Image Spectra** in the plot view.
3. Select the extracted spectra from the list to compare their reflectance curves.
4. Use location history to return to individual results. An **S** label indicates a scene-based result; an **A** label indicates an aggregated result. Selecting a location restores its corresponding mode and results.

Results from different sensors or mosaic modes at the same coordinates are kept separately. Location history holds up to 20 results; adding more will remove the oldest results.

![Comparing image spectra](GIFs/6_compare_image_spectra_spectra.gif)

## 6. Draw a transect

Use **Transect Abundance** to inspect abundance profiles along a line.

1. From the welcome panel, click **Jump to Plot View** or open the plot view after extracting a spectrum.
2. Click **Transect Abundance**.
3. In the transect panel, choose a **Sensor** and **Mosaic**.
4. Click **New Transect**, then single-click the map to add vertices. Double-click to finish the line.
5. Inspect the available abundance profiles. You can use **Export CSV** in the transect panel to download the profile data.

![Drawing a transect and exploring abundance profiles](GIFs/7_transect_abundance.gif)

## 7. Export your results

After extracting a point spectrum, use the download controls in the plot view:

- **Download HTML** saves an interactive report.
- **Download CSV** saves spectral data, including location and sensor/mosaic/scene metadata, observed spectra, and reference-library spectra.
- **PNG** export saves plot images.

Transect profiles have their own **Export CSV** control, described above.

![Exporting results](GIFs/8_exports.gif)

## Troubleshooting

- **No data at a location:** Try another point or another available mosaic mode. For scene-based data, try a different available scene. Coverage varies by sensor and product. AVIRIS-5 and Tanager coverage is currently very limited and intended for demonstration only.
- **Missing minerals or abundance:** A reflectance spectrum can be available even when mineral or abundance products are not available at the same location.
- **Cannot change the mosaic mode:** Mode switching is temporarily disabled while scene discovery or extraction is running. Wait for the request to finish.
- **No spectra to compare:** Extract spectra first, then open **Compare Image Spectra** and select results from the list.
- **A request is slow or fails:** Check your connection and try again. The app depends on external data services, which may be unavailable.

## Data sources

The app uses data services and libraries, including:

- [NASA EMIT L2B Mineralogy](https://www.earthdata.nasa.gov/data/catalog/lpcloud-emitl2bmin-001), including Group 1 and Group 2 products, and EMIT L2B Abundance derived from it.
- [NASA EMIT L2A Reflectance](https://www.earthdata.nasa.gov/data/catalog/lpcloud-emitl2arfl-001), served through [WMU ESRS](https://www.esrs.wmich.edu/) image services, and cloud-native [EMIT L3 Reflectance](https://www.earthdata.nasa.gov/data/catalog/lpcloud-emitl3rfl-002) hosted by LP DAAC as a fallback if ESRS L2 reflectance is unavailable.
- Additional EMIT products used to generate BAP mosaics, besides L2B mineralogy: [L1B Observation Geometry](https://www.earthdata.nasa.gov/data/catalog/lpcloud-emitl1brad-001), [L2A Cloud Mask V002](https://www.earthdata.nasa.gov/data/catalog/lpcloud-emitl2amask-002), and [L2B Fractional Cover](https://www.earthdata.nasa.gov/data/catalog/lpcloud-emitl2bfrcov-001).
- [JRC Global Surface Water Occurrence](https://global-surface-water.appspot.com/) for water masking.
- [USGS Spectral Library](https://www.usgs.gov/labs/spectroscopy-lab/usgs-spectral-library), the [Tetracorder](https://github.com/PSI-edu/spectroscopy-tetracorder) library, and associated diagnostic-feature definitions.
- For demonstration only (limited coverage): [AVIRIS-5 L2a Surface Reflectance](https://www.earthdata.nasa.gov/data/catalog/ornl-cloud-av5-l2a-rfl-2484-1) and the [Tanager Open Data Catalog](https://www.planet.com/data/stac/browser/tanager-core-imagery/catalog.json).

## Browser support and privacy

Use a current version of Chrome, Edge, Firefox, or Safari. Use a device with a large screen (e.g., a laptop) for the best experience.

The app makes requests to external data services. The app does not request or store user authentication data.

## Credits and contact

- [NASA EMIT mission](https://earth.jpl.nasa.gov/emit/) for EMIT products.
- [USGS spectroscopy lab](https://www.usgs.gov/labs/spectroscopy-lab) for spectral libraries and HTML sample descriptions.
- [Tetracorder expert system](https://github.com/PSI-edu/spectroscopy-tetracorder) for additional reference libraries and diagnostic absorption feature definitions.
- [WMU ESRS](https://www.esrs.wmich.edu/) for hosted image and feature services and web application hosting.
- Contact the developer: [Dr. Mustafa Kemal Emil](https://mkemalemil.github.io/).