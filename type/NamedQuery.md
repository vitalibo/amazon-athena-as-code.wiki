## Custom::AthenaNamedQuery

The `Custom::AthenaNamedQuery` resource creates Amazon Athena a named query. For more information, see CreateNamedQuery in the [Amazon Athena Documentation](http://docs.aws.amazon.com/athena/latest/APIReference/API_CreateNamedQuery.html).

### Topics

- [Syntax](#syntax)
- [Properties](#properties)
- [Property Types](#property-types)
- [Return Values](#return-values)

### Syntax

To declare this entity in your AWS CloudFormation template, use the following syntax:

#### JSON

```
{
  "Type" : "Custom::AthenaNamedQuery",
  "Properties" : {
    "ServiceToken" : "String",
    "Name" : "String",
    "Description" : "String",
    "Database" : "String",
    "Query" : {
      "S3Bucket" : "String",
      "S3Key" : "String",
      "QueryString" : "String"
    }
  }
}
```

#### YAML

```
Type: "Custom::AthenaNamedQuery"
Properties: 
  ServiceToken: "String"
  Name: "String"
  Description: "String"
  Database: "String"
  Query:
    S3Bucket: "String"
    S3Key: "String"
    QueryString: "String"
```

### Properties

#### ServiceToken

The Amazon Athena Resource Provisioner Lambda function ARN that was given to the template developer by the service provider to access the service. The service token must be from the same region in which you are creating the stack.

**Required**: Yes <br> 
**Type**: String <br> 
**Update requires**: Updates are not supported

#### Name

The plain language name for the query.

**Required**: Yes <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 128. <br>
**Update requires**: Replacement

#### Description

A brief explanation of the query.

**Required**: No <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 1024. <br>
**Update requires**: Replacement

#### Database

The database to which the query belongs.

**Required**: Yes <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 32. <br>
**Update requires**: Replacement

#### Query

The source code of your named query. You can point to a file in an Amazon Simple Storage Service (Amazon S3) bucket or specify your source as inline text.

**Required**: Yes <br>
**Type**: [Object](#named-query-source) <br>
**Update requires**: Replacement

### Property Types

#### Named Query Source

##### S3Bucket

The name of the S3 bucket that contains the source of your Named Query.

**Required**: Conditional Specify both the S3Bucket and S3Key properties or specify the QueryString property. <br>
**Type**: String 

##### S3Key

The location and name of the .sql file that contains y+our source. If you specify this property, you must also specify the S3Bucket property.

**Required**: Conditional Specify both the S3Bucket and S3Key properties or specify the QueryString property. <br>
**Type**: String

##### QueryString

The text of the query itself. In other words, all query statements.

**Required**: Conditional Specify both the S3Bucket and S3Key properties or specify the QueryString property. <br>
**Type**: String

### Return Values

#### Ref

When the logical ID of this resource is provided to the Ref intrinsic function, Ref returns the unique ID of the query.

For more information about using the Ref function, see [Ref](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-ref.html).

#### Fn::GetAtt

Fn::GetAtt returns a value for a specified attribute of this type. The following are the available attributes and sample return values.

- **NamedQueryId** - The unique ID of the query.

For more information about using Fn::GetAtt, see [Fn::GetAtt](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-getatt.html).
