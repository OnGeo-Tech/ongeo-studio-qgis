# OnGeo US Parcel Explorer – Nationwide U.S. Parcel Data for QGIS

![OnGeo US Parcel Explorer – nationwide U.S. parcel data and property lines for QGIS](assets/branding/hero-banner.png)

<p align="center">
  <img src="assets/branding/badges/qgis-version.svg" alt="QGIS 3.22+" height="24">
  <img src="assets/branding/badges/free-install.svg" alt="Free to install" height="24">
  <img src="assets/branding/badges/coverage.svg" alt="USA coverage" height="24">
  <a href="LICENSE"><img src="assets/branding/badges/code-license.svg" alt="GPL-3.0-or-later code license" height="24"></a>
</p>
<p align="center">
  <a href="https://plugins.qgis.org/plugins/ongeo_us_parcel_search/"><img src="assets/branding/install-in-qgis.png" width="184" alt="Install OnGeo US Parcel Explorer in QGIS"></a>
  <a href="docs/us-parcel-data-coverage.md"><img src="assets/branding/view-coverage.png" width="180" alt="Explore U.S. parcel data coverage"></a>
</p>

**OnGeo US Parcel Explorer** is a free-to-install QGIS plugin for nationwide U.S. parcel data and property lines. Search by address or APN, explore property boundaries, and add selected parcels directly to your GIS project.

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/address.svg" width="38" alt=""><br><strong>Address Search</strong><br>Locate properties by street address.</td>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/apn.svg" width="38" alt=""><br><strong>APN Lookup</strong><br>Find parcels by Assessor’s Parcel Number.</td>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/boundaries.svg" width="38" alt=""><br><strong>Property Boundaries</strong><br>Explore property lines and add selected parcels.</td>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/integration.svg" width="38" alt=""><br><strong>Native QGIS Integration</strong><br>Work directly in your GIS project.</td>
  </tr>
</table>

## Nationwide U.S. parcel coverage

The OnGeo dataset contains **158M+ parcel records** across all 50 U.S. states, Washington, D.C., and four U.S. territories. Parcel data is available in **3,225 of 3,235 counties and county equivalents (99.69% county-level availability)**.

[![U.S. parcel data coverage map by state and county](assets/coverage/us-parcel-coverage-map.png)](docs/us-parcel-data-coverage.md)

[**Explore parcel data coverage by state and county →**](docs/us-parcel-data-coverage.md)

## Explore property lines in QGIS

View land parcel boundaries and available parcel identifiers directly on your map.

[![Residential property lines and parcel identifiers in QGIS](assets/screenshots/qgis-us-property-lines.png)](docs/property-lines-qgis.md)

<table>
  <tr>
    <td width="50%" valign="top"><strong>Search by address</strong><br><a href="docs/parcel-address-search.md"><img src="assets/screenshots/qgis-parcel-address-search.png" alt="Address search in QGIS – Quinlan, Texas" width="100%"></a><br><a href="docs/parcel-address-search.md">Find a parcel by address →</a></td>
    <td width="50%" valign="top"><strong>Search by APN</strong><br><a href="docs/apn-lookup-qgis.md"><img src="assets/screenshots/qgis-parcel-apn-lookup.png" alt="APN lookup in QGIS – St. Lucie County, Florida" width="100%"></a><br><a href="docs/apn-lookup-qgis.md">Find a parcel by APN →</a></td>
  </tr>
</table>

### Identify parcels and view property information

Select a parcel to view its available identifier, location and address, or continue to the full OnGeo property report.

![Selected parcel and property information in QGIS](assets/screenshots/qgis-parcel-identification.png)

[Work with selected parcels in QGIS](docs/add-parcels-to-qgis.md)


Basemap: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

## Popular use cases

<table>
  <tr>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/real-estate.svg" width="38" alt=""><br><strong>Real Estate</strong><br>Property research and site analysis.</td>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/planning.svg" width="38" alt=""><br><strong>Urban Planning</strong><br>Land-use and development planning.</td>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/environment.svg" width="38" alt=""><br><strong>Environmental</strong><br>Land and environmental studies.</td>
    <td width="25%" align="center" valign="top"><img src="assets/branding/icons/research.svg" width="38" alt=""><br><strong>Research &amp; Education</strong><br>GIS projects and land research.</td>
  </tr>
</table>

## Get started in 3 steps

<table>
  <tr>
    <td width="33%" align="center" valign="top"><img src="assets/branding/steps/step-1.png" width="52" height="52" alt="Step 1"><br><strong>Open QGIS</strong><br>Go to <strong>Plugins → Manage and Install Plugins</strong>.</td>
    <td width="34%" align="center" valign="top"><img src="assets/branding/steps/step-2.png" width="52" height="52" alt="Step 2"><br><strong>Install the plugin</strong><br>Search for <strong>OnGeo US Parcel Explorer</strong> and click Install Plugin.</td>
    <td width="33%" align="center" valign="top"><img src="assets/branding/steps/step-3.png" width="52" height="52" alt="Step 3"><br><strong>Sign in</strong><br>Sign in with your OnGeo account and start exploring parcels.</td>
  </tr>
</table>

<p align="center"><a href="https://plugins.qgis.org/plugins/ongeo_us_parcel_search/"><img src="assets/branding/install-in-qgis.png" width="184" alt="Install OnGeo US Parcel Explorer in QGIS"></a></p>

## Documentation

- [U.S. parcel data coverage by state and county](docs/us-parcel-data-coverage.md)
- [How to find property lines in QGIS](docs/property-lines-qgis.md)
- [How to search parcels by APN in QGIS](docs/apn-lookup-qgis.md)
- [How to find a land parcel by address in QGIS](docs/parcel-address-search.md)
- [How to add selected parcel boundaries to QGIS](docs/add-parcels-to-qgis.md)

## Frequently asked questions

**Why are parcel boundaries not visible?** Enable the parcel layer, make sure it is above the basemap, zoom in, and check your sign-in status.

**Can I add a parcel to my QGIS project?** Yes. Select a search result to retrieve the individual parcel boundary. See [how to add selected parcels](docs/add-parcels-to-qgis.md).

## About OnGeo & support

Developed by [OnGeo](https://ongeo.com/) · [Contact us](mailto:qgis@ongeo.com) · [Report an issue](https://github.com/OnGeo-Tech/ongeo-studio-qgis/issues)

If you find the plugin useful, consider starring this repository.

Plugin code: [GPL-3.0-or-later](LICENSE). Parcel boundaries are informational and do not replace a professional land survey.
