# Description
This module is the SQL version of the existing SaferOQL module. Since it operates directly on SQL, you can utilize the full range of SQL functionality. While you are not constrained by OQL-specific limitations or dialects, please note that you must explicitly write JOINs for association tables.  

The 2WaySQL conversion mechanism utilizes the runtime of DBFlute, a Japanese open-source project. Consequently, the prefix "pmb." is mandatory for parameters within the 2WaySQL.
It looks like this:
```
select
	"name","lastlogin","blocked","active","isanonymous"
from
	"system$user"
/*BEGIN*/
where
	/*IF pmb.Name != null*/
	"name" like  '%' || /*pmb.Name*/'Admin' || '%'
	/*END*/
	/*IF pmb.Blocked != null*/
	and "blocked" = /*pmb.Blocked*/'false'
	/*END*/
	/*IF pmb.Active != null*/
	and "active" = /*pmb.Active*/'true'
	/*END*/
	/*IF pmb.IsAnonymous != null*/
	and "isanonymous" = /*pmb.IsAnonymous*/'false'
	/*END*/
/*END*/
```
- For configure parameters such as 'pmb.Name' you can use parameter-adding actions like AddStringParameter.
- It is recommended to organize files by creating subfolders based on module names and further categorizing them by function.  
- Ensure the file encoding is UTF-8 (without BOM).  
- Prefix filenames with "INS_", "SEL_", "UPD_", or "DEL_" to correspond with CRUD operations.  
- Due to Mendix's architecture regarding automatic ID generation, only association entities can be inserted using this function.  
- In Linux-based environments such as MxCloud, the file system is case-sensitive; therefore, exercise caution when specifying folder and file names.
- In this module, the DBFlute runtime is used solely to parse 2WaySQL and convert it into standard SQL; therefore, other DBFlute features are not supported.
- Transactions for access to the internal database use the microflow's context.


You can access not only the Mendix app's internal database but also external databases.
To access an external database, you must register the external data source using the `RegisterExternalDataSource` action within the `AfterStartUp` event when the app starts.
Then, specify the external data source directive within the 2WaySQL as shown below.
```
-- @YourExtDataSourceName@ 
-- ^^^^^^^^^^^^^^^^^^^^^^^ It's the external data source directive
select
 name, description
from
 your_external_table
```
Note:
- Transaction control defaults to auto-commit when accessing external data sources. If you need to use transactions for external database access, you can control the start and end/abend of the transaction from a microflow using the actions located in the `JavaActions/Transaction` folder.
- The JDBC driver to be used must be downloaded using Studio Pro's Java dependency definitions.

A simple sample is included in the `_Sample` folder, so we recommend checking it first.

# Advanced usages
- 'in' clause with AddListParameter action
```
select
	"name","address","birthdate","id" as IdValue
from
	"yourModule$employee"
/*BEGIN*/
where
    -- Before calling the RetrieveByTwoWaySql action,
    --  use the AddListParameter action to set a list containing three TwoWaySQL.StringValue objects -with the values ​like ​'Liam', 'Noah', and 'James'—under the name 'NameList'.
	/*IF pmb.NameList != null*/
	"name" in /*pmb.NameList*/('Liam','Noah','James')
	/*END*/
/*END*/
```
- Perform a batch insert using the 2Way 'FOR-NEXT-END' construct
```
insert into employee_on_external_db
(
    Name,
    Address
)
values
-- Before calling UpdateByTwoWaySql,
--  use the AddListParameter action to set the list of employee entities (from your application) that you wish to insert in bulk, under the name "EmployeeList".
-- Since there is a limit on the length of SQL statements in the DBMS, it is recommended to split the data into appropriate batch sizes for execution.
-- You cannot insert data into the Mendix internal database.
/*FOR pmb.EmployeeList*/
/*NEXT ','*/( 
    /*#current.Name*/'test_name',
    /*#current.Address*/'test_address'
)
/*END*/

```
- Mock `RetrieveByTwoWaySql`/`CountRowsByTwoWaySql`/`ExportExcelByTwoWaySql` to return data/count from Excel.  
Mock `ExportCsvByTwoWaySql` to return data from Excel into CSV.
```
$$MOCK_EXCEL$$ $RESOURCES/sql/mockdata/YourMockData.xlsx
-- ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
-- This directive loads mock data from an Excel (xlsx) file and returns it in place of actual SQL execution results.
-- It must be placed at the very beginning of the SQL file.
-- If prefixed with `-- `, mocking is disabled; this requirement enforces an explicit declaration that the SQL is in a mocked state. Since mocked SQL causes errors in `TwoSqlTestResult_Overview`, it can be screened prior to committing code or releasing the application.
-- Data mapping is performed by matching the column names in the first row of the Excel file with the entity's attribute names.
-- While the Excel file path must be specified as a full path, the `$HOME` variable (user's home directory), the `$TWSMOCKER` variable (An JVM system property or OS environment variable with name of 'TWSMOCKER') and the `$RESOURCES` variable (the deployment's `resources` directory) can be used. And to ensure compatibility with Linux environments, it is recommended to use `/` as the separator, even on Windows.
-- To use this feature, the TwoWaySQLMocker module must be included in the application.
-- Please specify date and time entries in Excel files using the ISO 8601 format.
```
- Mock `RetrieveByTwoWaySql`/`CountRowsByTwoWaySql`/`UpdateByTwoWaySql` to call mocker Microflow.
```
$$MOCK_MICROFLOW$$ YourModule.MOC_YourRetrieveByTwoWaySql
-- ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
-- This directive calls a specified "mocker" Microflow and returns its return value instead of the actual SQL execution result.
-- It must be placed at the very beginning of the SQL file.
-- If prefixed with `-- `, mocking is disabled; this requirement enforces an explicit declaration that the SQL is in a mocked state. Since mocked SQL causes errors in `TwoSqlTestResult_Overview`, it can be screened prior to committing code or releasing the application.
-- To use this feature, the TwoWaySQLMocker module must be included in the application.
```
- Mock `RetrieveByTwoWaySql`/`CountRowsByTwoWaySql`/`UpdateByTwoWaySql` to output log its parameters.
```
$$MOCK_LOGGING$$
-- ^^^^^^^^^^
-- This directive simply outputs the parameters to the log.
-- It must be placed at the very beginning of the SQL file.
-- If prefixed with `-- `, mocking is disabled; this requirement enforces an explicit declaration that the SQL is in a mocked state. Since mocked SQL causes errors in `TwoSqlTestResult_Overview`, it can be screened prior to committing code or releasing the application.
-- To use this feature, the TwoWaySQLMocker module must be included in the application.
```
- Mock `RetrieveByCriteria` to redirect operation on-memory h2db table with import data from Excel.  
The Criteria mocking feature loads Excel data into an internal, in-memory H2 database and executes SQL operations against it; consequently, `WHERE` and `ORDER BY` operations are also mocked.  
When using this function, Enable `resources/sql/criteria-mocks.json` and define your mock definitions.
```
{
  "enabled": true,
  "mocks": [
    {
      "dataSourceName": "YourAppsExtDataSourceName",
      "tableName": "YourAppsTableName",
      "paramOrDtoType": "ModuleName.EntityName",
      "excelPath": "You_can_use_variable_$RESOURCES_or_$TWSMOCKER_or_$HOME_to_complement_the_path.",
      "sheetName": "If_omitted_tableName_is_used."
    },
    {
      "dataSourceName": "EXT_DB",
      "tableName": "EMPLOYEE",
      "paramOrDtoType": "MyFirstModule.ExtEmployee",
      "excelPath": "$RESOURCES/sql/mockdata/employee_data.xlsx",
      "sheetName": "EMPLOYEE"
    }
  ]
}
```
# Additional Features
## Criteria
- In version 2.10.0, we introduced a "Criteria" feature that allows access to an external database without the need to write SQL.
This feature enables searches on a single table (without joins) using only "AND" conditions, all without requiring the manual writing of SQL statements.
It also incorporates a mechanism designed to verify consistency with the database schema in advance. By registering the combinations of data sources, tables, and entities within the `AfterStartup` phase, you can use the "CriteriaMappingTestResult_Overview" screen to proactively detect any field mismatches. (Currently, this only supports checking for matches in field names.)
## TwoWaySqlExtension
- TwoWaySqlExtension is an add-on module for Mendix Studio Pro (v11.12 or later) designed for development using the TwoWaySQL, SaferOQL and jXLSer modules. It allows you to open SQL/OQL/XLSX files in an external editor directly from the Microflow editor in Studio Pro with a single action (Ctrl+Shift+K).
- You can download it from https://marketplace.mendix.com/link/component/309653.

# Restrictions
- When passing a parameter to a column with a time zone (TIMESTAMP WITH TIME ZONE) in an external database, the value is interpreted based on the session time zone.
- In v2.13.0, list parameters (other than those used in the IN clause) were internally changed from proxy classes to Maps, so it is no longer possible to traverse associations within SQL.
- To maintain simplicity, the current internal implementation for creating a DataSource supports only the standard, classic method using a username and password with `HikariDataSource`. However, since the public `twowaysql.integration.putExtDataSource(name, dataSource)` method allows you to configure a data source externally, you can set up your own data source —such as one authenticated via mTLS/TCPO, Auth 2.0, etc— from outside the library. Please refer to the sample implementation of RegisterOracleMtlsExternalDataSource.

# Dependencies
- dbflute-runtime
- commons-csv
- HikariCP
