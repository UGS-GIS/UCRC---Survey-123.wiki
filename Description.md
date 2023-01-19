This Survey 123/Field Maps application was built so that the UCRC could inventory all of their boxes. This schema is a completely new schema and the web application will need to be rebuilt to accept this new schema. When the web application is rebuilt, move this new schema into the energy_min production database. 


The Survey 123 database schema is very different than the schema hosted on the live web application. The web application is located at -- https://geology.utah.gov/apps/rockcore/.The Github account for the web application is located at https://github.com/UGS-GIO/rockcore and https://github.com/UGS-GIO/rockcore/wiki/Database-documentation

The plan is to use rebuild the web application, using the same schema as the Field Maps app, once the UCRC is done inventorying their boxes. At some point in the future, save the Field maps data layers into the Energy_Min production SDE and then publish the new data layers to ArcGIS Server. Once done, provide the schema and the data service location on ArcGIS Server to Jay Hill. At that time, he will start to rebuild the application using the new data layers and the new schema. Once he is done and we have converted over to the new web application, delete the existing Rockcore web application layers that are hosted on AGOL (data service locations for the layers you need to delete are at https://github.com/UGS-GIO/rockcore/wiki/Data---Service-locations)




