## Custom::AthenaTable

The `Custom::AthenaTable` resource creates Amazon Athena a table. For more information, see `CREATE TABLE` in the [Amazon Athena User Guide](http://docs.aws.amazon.com/athena/latest/ug/ddl/create-table.html).

### Topics

- [Syntax](#syntax)
- [Properties](#properties)
- [Property Types](#property-types)
- [Return Values](#return-values)

### Syntax

To declare this entity in your AWS CloudFormation template, use the following syntax:

##### JSON

```
{
  "Type" : "Custom::AthenaTable",
  "Properties" : {
    "ServiceToken" : "String",
    "Name" : "String",
    "Database" : "String",
    "Schema" : [
      {
        "Name" : "String",
        "Type" : "String",
        "Comment" : "String"
      }
    ],
    "Comment" : "String",
    "Partition" : [
      {
        "Name" : "String",
        "Type" : "String",
        "Comment" : "String"
      }
    ],
    "RowFormat" : {
      "SerDe" : "String",
      "Properties" : [
        {
          "Name" : "String",
          "Value" : "String"
        }
      ]
    },
    "StoredAs" : "String",
    "Location" : "String",
    "Properties" : [
      {
        "Name" : "String",
        "Value" : "String"
      }
    ]
  }
}
```

##### YAML

```
Type: "Custom::AthenaTable"
Properties: 
  ServiceToken: "String"
  Name: "String"
  Database: "String"
  Schema:
    - Name: "String"
      Type: "String"
      Comment: "String"
  Comment: "String"
  Partition:
    - Name: "String"
      Type: "String"
      Comment: "String"
  RowFormat:
    SerDe: "String"
    Properties:
      - Name: "String"
        Value: "String"
  StoredAs: "String"
  Location: "String"
  Properties:
    - Name: "String"
      Value: "String"
```

### Properties

#### ServiceToken

The Amazon Athena Resource Provisioner Lambda function ARN that was given to the template developer by the service provider to access the service. The service token must be from the same region in which you are creating the stack.

**Required**: Yes <br> 
**Type**: String <br> 
**Update requires**: Updates are not supported

#### Name

A name for the Amazon Athena external table.

**Required**: Yes <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 128. <br>
**Update requires**: Replacement

#### Database

A name for the Amazon Athena database.

**Required**: Yes <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 32. <br>
**Update requires**: Replacement

#### Schema

Specifies the name for each column to be created, along with the column's data type. 

**Required**: Yes <br>
**Type**: [List of Objects](#column) <br>
**Update requires**: No Interruption

#### Comment

Creates the comment table property.

**Required**: No <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 1024. <br>
**Update requires**: No Interruption

#### Partition

Creates a partitioned table with one or more partition columns.

**Required**: No <br>
**Type**: [List of Objects](#column) <br>
**Update requires**: No Interruption

#### RowFormat

Specifies the row format of the table and its underlying source data.

**Required**: No <br>
**Type**: [Objects](#row-format) <br>
**Update requires**: No Interruption

#### StoredAs

Specifies the file format for table data. If omitted, TEXTFILE is the default. Options are: 
- SEQUENCEFILE
- TEXTFILE
- RCFILE
- ORC
- PARQUET
- AVRO
- INPUTFORMAT input_format_classname OUTPUTFORMAT output_format_classname

**Required**: No <br>
**Type**: String <br>
**Update requires**: No Interruption

#### Location

Specifies the location where table files and metastore will exist. The location must be an Amazon S3 location.

**Required**: No <br>
**Type**: String <br>
**Update requires**: Updates are not supported

#### Properties

Allows you to specify custom metadata properties for the table definition.

**Required**: No <br>
**Type**: [List of Objects](#property) <br>
**Update requires**: No Interruption

### Property Types

#### Column

##### Name

The column name value

**Required**: Yes <br>
**Type**: String

##### Type

The column type value. The types value can be any of the following: 

- primitive_type
  - TINYINT
  - SMALLINT
  - INT
  - BIGINT
  - BOOLEAN
  - DOUBLE
  - STRING
  - BINARY
  - TIMESTAMP
  - DECIMAL [ (precision,scale) ]
  - DATE (not supported for PARQUET file_format)
  - VARCHAR
- array_type
  - ARRAY < data_type >
- map_type
  - MAP < primitive_type, data_type >
- struct_type
  - STRUCT < col_name : data_type [COMMENT col_comment] [, ...] >

**Required**: Yes <br>
**Type**: String

##### Comment

The column comment value

**Required**: No <br>
**Type**: String

#### Property

##### Name

The key name of the property

**Required**: Yes <br>
**Type**: String

##### Value

The value for the property

**Required**: Yes <br>
**Type**: String

#### Row Format

##### SerDe

Indicates the SerDe to use.

**Required**: Yes <br>
**Type**: String

##### Properties

Provide one or more custom properties allowed by the SerDe

**Required**: No <br>
**Type**: String

### Return Values

#### Ref

When the logical ID of this resource is provided to the Ref intrinsic function, Ref returns the unique ID of the table.

For more information about using the Ref function, see [Ref](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-ref.html).

#### Fn::GetAtt

Fn::GetAtt returns a value for a specified attribute of this type. The following are the available attributes and sample return values.

- **Name** - The Amazon Athena external Table name.

For more information about using Fn::GetAtt, see [Fn::GetAtt](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-getatt.html).
