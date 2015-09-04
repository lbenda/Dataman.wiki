Quick Start

# Session configuration #
Session is configurable from menu Tools -> Options -> DBApp -> DB Configuration

## Extended configuration ##
Extended configuration is used for more specific configuration of DB tool. As audit loging of table, or show combo box for selecting enumeration values.

The extended configuration can be stored in file or in database.

The schema of configuration: [ExConf.xsd](https://raw.githubusercontent.com/lbenda/DBApp/master/xsd/src/main/resources/ExConf.xsd)

The image of XSD structure for better uderstanding: ![Structure of XSD](https://github.com/lbenda/DBApp/wiki/ExConf.png)
([Structure of XSD in SVG](https://github.com/lbenda/DBApp/wiki/ExConf.svg))

## Audit ##
System can audit changes in table or schema. It's not same as versionging, because applicaiton can't return back to previous version, but audit give user information about previous states of database.

Auditing is switch on by extended configuration. The elements: **schema** and **table** can hold one element **audit** which define how application write audit data. If user switch on audit on whole schema, then all tables is audit expect table which have different configuration by element **audit**.

The element **audit** require atribute *type* which specify type of auditing. Any type of auditing then need some othere configuration as attribute, or subelement of element **audit**, the table bellow describe it.


| Audit type  | Description | Additonal configuration |
| ----------- | ----------- | ----------------------- |
| **none**          | The audit is switch off for schema or table  |                         |
| **sqlLogToTable** | Write executed SQL including parameters as string to log table | In the databse must be create audit table type 1. In element **targetLogTable** is defined catalog, schema and name of table where log is saved. |

Audit tables structure
* Type 1:
  ```create schema.table.auditTable {
      id IDENTITY,
      user VARCHAR(100),
      created TIMESTAMP,
      log VARCHAR(65536)
  }```
