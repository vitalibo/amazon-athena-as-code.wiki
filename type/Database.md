## Custom::AthenaDatabase

The `Custom::AthenaDatabase` resource creates Amazon Athena a database. For more information, see `CREATE DATABASE` in the [Amazon Athena User Guide](http://docs.aws.amazon.com/athena/latest/ug/ddl/create-database.html).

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
  "Type" : "Custom::AthenaDatabase",
  "Properties" : {
    "ServiceToken" : "String",
    "Name" : "String",
    "Location" : "String",
    "Properties" : [
      {
        "Name" : "String",
        "Value" : "String"
      }
    ],
    "Comment" : "String"
  }
}
```

##### YAML

```
Type: "Custom::AthenaDatabase"
Properties: 
  ServiceToken: "String"
  Name: "String"
  Location: "String"
  Properties:
    - Name: "String"
      Value: "String"
  Comment: "String"
```

### Properties

#### ServiceToken

The Amazon Athena Resource Provisioner Lambda function ARN that was given to the template developer by the service provider to access the service. The service token must be from the same region in which you are creating the stack.

**Required**: Yes <br> 
**Type**: String <br> 
**Update requires**: Updates are not supported

#### Name

A name for the Amazon Athena database.

**Required**: Yes <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 32. <br>
**Update requires**: Some Interruption

#### Location

Specifies the location where database files and metastore will exist. The location must be an Amazon S3 location.

**Required**: No <br>
**Type**: String <br>
**Update requires**: Updates are not supported

#### Properties

Allows you to specify custom metadata properties for the database definition.

**Required**: No <br>
**Type**: [List of Objects](#property) <br>
**Update requires**: No Interruption

#### Comment

A brief explanation of the database.

**Required**: No <br>
**Type**: String <br>
**Length Constraints**: Minimum length of 1. Maximum length of 1024. <br>
**Update requires**:  Updates are not supported

### Property Types

#### Property

##### Name

The key name of the property

**Required**: Yes <br>
**Type**: String

##### Value

The value for the property

**Required**: Yes <br>
**Type**: String

### Return Values

#### Ref

When the logical ID of this resource is provided to the Ref intrinsic function, Ref returns the Amazon Athena Database name.

For more information about using the Ref function, see [Ref](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-ref.html).

#### Fn::GetAtt

Fn::GetAtt returns a value for a specified attribute of this type. The following are the available attributes and sample return values.

- **Name** - The Amazon Athena Database name.

For more information about using Fn::GetAtt, see [Fn::GetAtt](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-getatt.html).
