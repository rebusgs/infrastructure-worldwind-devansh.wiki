# USGS Visualization Portal

The USGS Visualization Portal is a tool for analyzing the collective myriad of data that is made available by the US Geological Survey. While there are existing visualization tools available online for the USGS (through ArcGIS Online for Organizations and other services), the goal of this app was to make a potential one-stop-shop where the variety of existing data could be visualized on a single platform. The intention is to give the users a means by which they could interact with multiple data sets and types and discover/explore the intricacies that arise when working with multiple, complex data layers together.

So far, the development of this integrative data visualization platform has been done in Javascript 1.7 with standard HTML, and it has made use of CDNs in order to access items like jquery, bootstrap (bootstraptoggle.com), and data tables (datatables.net) to benefit from existing sources that have specific, favorable functionalities or aesthetics.

# Future Contributions

Given that this is an incomplete beta, there is still a lot of work that must be done to improve upon what is already provided. Below is a list of some of the more immediate things that a new contributor or developer can work on.

* Add legends for non-WMS layers when available

* Add metadata regarding individual layers such as zoom-depth required for adequate viewing and additional details.

* Investigate rendering inconsistencies. Sometimes, loaded layers may take up to a minute to fully render. This rarely happens with basic layers like Blue Marble and USGS Topo Map, but can occasionally happen and should be investigated and prevented in the future.

* Modify the UI to group layers that together tell a story. One should consult specialists to discover which groupings are most appropriate.

* Include GeoCode search functionality.

* Activation of provided WorldWind navigation tools in lower left panel.

# Current Functionality

The primary functionality of the application is based on the relationship between the **Layer Control** and **Retrieve Layer** functionalities. Currently, the Layer Control menu offers a list that is representative of what the user can immediately view on the globe. Each layer in Layer Control contains its own data and each table entry allows for users to toggle visibility, set opacity, and access metadata from the WMS and WMTS layers provided. Parallel to this, the Retrieve Layers functionality allows users to expand on what is available in the Layer Control menu by loading in data that is available online, but is not yet on the globe. This data is not initially loaded in for the sake of amortizing efficiency. Instead, the Layer Control and Retrieve Layer menus are both constructed by building HTML div nodes using Javascript and then filling in the data we want generically, but only when the user requests the data.

Beyond efficiency, the other major benefit of this design was that the medium between the data and the globe is as generic as possible, and so much of the work of differentiating between data types and different WMS file formats is done before the data layers are loaded onto the globe. The essential idea is that this application should not be responsible for hosting or storing the data that it visualizes, but should instead be able to access the available data after the request is made.

# Preparations

To any future contributors, I can recommend a few sources/tips that will make your lives a bit easier.

1. WorldWind Web Examples (https://worldwind.arc.nasa.gov/web/examples/) and Web WorldWind Docs (https://worldwind.arc.nasa.gov/web/docs/). Familiarize yourself with these two links as they will be a constant reference when building upon this application. WorldWind has been in development for quite a while, so while not everything you need will be perfectly built in, it's a good start to see what is already possible with the software.

2. View existing visualization platforms (Such as the ones that ArcGIS hosts for individual data layers, for example) to get a greater understanding of what functionalities are missing from the current implementation as well as what the current application has that is a plus.

3. Study the individual pieces of the application's source code. Note that there are a lot of different versions of the function "createWMSlayer". These were adopted from a single, simpler function from the WorldWind Web Examples, but each of them addresses the slightly different formatting that the WMS files I was assigned to put on the globe came in. I had to make the choice to diversify my code here at this point to make the rest of the code as generic and applicable as possible. Because of this, the interactions between the data, the menus, and the globe are as simple as possible even if there is some complication or finesse related to actually accessing the data and molding it into a form appropriate for the WorldWind platform.

# Contacts

Beta-Developer: Devansh Raizada Vaid, www.github.com/raizadaberkeley
USGS Director of Innovation Center: Jonathan Stock, jstock@usgs.gov
National Map Survey Correspondent: Rick Brown, reb@usgs.gov
GIS Coordinater: Amber Wittner, awittner@usgs.gov
