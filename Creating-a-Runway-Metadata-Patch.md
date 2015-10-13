# Steps to create a Runway Metadata Patch
1. Enable logging of SQL statements and then perform the necessary changes to the metadata either through XML or from Java.  Enable SQL logging by adding the following code to the start of the main method:

     Database.enableLoggingDMLAndDDLstatements(true);

2. Copy the logged SQL to a new .sql file located under 'runwaysdk-metadata-patcher/src/main/resources/scripts/DATABASE_VENDOR/'.  The .sql file must be named with the following format:  XXX_ZZZZ.sql where XXX is a unique change number and ZZZZ is a descriptor of the changes.  E.g. 001_InitialSetup.sql 

3. Rebuild the database.

4. Execute com.runwaysdk.system.metadata.MetadataPatcher to patch your database using DbDeploy.

5. Export out a new metadata.xml file by executing com.runwaysdk.dataaccess.io.XMLExporter.

6. Rebuild the database with the metadata.xml file.

7. Verify that the changelog table in the database now has an entry for the new change number.