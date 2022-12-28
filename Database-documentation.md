Field descriptions - monitoring locations: https://docs.google.com/spreadsheets/d/1v5ZCkXH8wTiPPDueov21UQphPb7E_xiV0NBMjib0JoE/edit#gid=1252278632

Database and workflow diagram (All lucid and Gdrive documents are maintained by Paul): https://drive.google.com/file/d/1NMRfUyCOexRFhDyIKVLxwHzyGDKHin6g/view

https://lucid.app/lucidchart/512cfe76-6641-43c7-8f77-c483c193e4b5/edit?page=0_0#

https://lucid.app/lucidchart/822ae179-4c93-4173-b145-6557bd85eb0f/edit?page=eNbqbEM6f5NI#

All date columns must be formatted by day-month-year military time. For example October 2, 2020 at 1pm would be 02-10-2020 13:00

Data service (must be overwritten with new data): https://webmaps.geology.utah.gov/arcgis/rest/services/Groundwater/GWDP/MapServer

Below are the layer ids for the data service:
![image](https://user-images.githubusercontent.com/11522897/209836891-fa57eb6b-03da-40d2-b5d9-09bef371e241.png)





NGWMN information:

UGS groundwater data is shared via this web application and with the USGS - NGWMN services. To share data with NGWMN, use the workflow here: https://docs.google.com/document/d/1tGEZSZwXTcc4r_GYo5lX6vQPCoJqXrPdrm5BvKx_du0/edit?usp=sharing 

**Data additions workflow**: Paul or I create a version of the database (Paul appends data to the readings table and I append data to the flow table and the notes table) and append the data to the version. Once added, the post/reconcile process is run to post and reconcile to the SAFETY version. Once that is done, the SAFETY version is posted to the DEFAULT version. I run compress, and anaylze datasets at this time too. Once completed, the summary table script also must be run to create the tables that feed the web application. The tables that feed the web application are called "readings_day_avg", "readings_month_avg", "flow_day_avg" and "flow_month_avg" in the database. Creating query layers didn't work, so we chose to create tables instead (query layers were too slow). The reconcile/post script and the summary table script are in this github account (https://github.com/UGS-GIO/groundwaterMonPortal/tree/master/python_scripts). If the scripts don't work, run the reconcile/post process in ArcGIS Pro, then run the summary script in you favorite IDE. Once done, go to ArcGIS Server and restart the groundwater-gwdp service. You might have to repeat the entire process multiple times for unknown reasons. 

When **_appending data_** it is very important that you check the format of the date field (readingdate in the readings table and flowdate in the flow table).  Data is often in the month-day-year format when given to our program, as spreadsheets. HOWEVER, the database reads data as day-month-year, which means if you append the data with month-day-year, it will not have the right date. I manipulate the data in excel to day-month-year time. Paul always uses the following format and it loads properly too: YYYY-MM-DD HH:MM:SS (ex. 2021-10-16 15:00:00)  It is wise to append one record and check that the date time was read correctly before appending more. It is also wise to check data for duplicates before appending it. The easiest check for duplicates is in pgadmin using the SQL query, included with the python scripts in this github project. 