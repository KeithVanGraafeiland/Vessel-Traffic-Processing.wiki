Welcome to the Vessel-Traffic-Processing wiki!

The goal of this project is to completely automate AIS data processing into tracks and supporting deliverables to support the [Esri U.S. Vessel Traffic Web Application](https://livingatlas.arcgis.com/vessel-traffic/).

Vessel traffic is obtained from [Marine Cadastre](https://marinecadastre.gov/AIS/) and is provided by USCG, BOEM, and NOAA.  Additional information can be found on the website.  AIS data is currently available for years 2009 thru 2020.

Monthly tracks organized into separate yearly file geodatabases. 
Example: "US_Vessel_Traffic_2020.gdb"
* US_Vessel_Traffic_2020_01
* US_Vessel_Traffic_2020_02
* US_Vessel_Traffic_2020_03

**Field Attributes**
* Start_Date
* End_Date
* vessel_type
* vessel_group
* vessel_class
* vertices
* MEAN_COG (Course Over Ground)
* MEAN_SOG (Speed Over Ground)
* length
* width
* draft
* month
* day
* transceiver class (not available prior to 2017)

