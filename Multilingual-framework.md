# Applies to
Digital Workplace 3.4 and above

# Overview
The Multilingual framework will recognize whether the site has multilingual enabled, and will alter the query accordingly.

# UserContext Properties
The UserContext object has several properties related to multilingual, to assist a developer in determining the language of the user.


| Property| Type                | Description|
| ------------- |---------------------| ------------|
| FallbackLanguageId | Number              | The id code for the fallback language of the user.  |
| LanguageCode| String              | The _ll_-_cc_ code for the language of the user, example en-us or fr-fr. |
| LanguageId| Single line of text | The id code for the language of the user, example 1033 for English (US) or 1034 for Spanish (ES). |

These properties can be accessed via the following calls:

    Akumina.Digispace.UserContext.FallbackLanguageId
    "1033"

    Akumina.Digispace.UserContext.LanguageCode
    "es-es"

    Akumina.Digispace.UserContext.LanguageId
    1034

# ConfigurationContext Properties
The ConfigurationContext and UserContext objects have several properties related to multilingual, to assist a developer in determining the site language as well as the language of the user.


| Property| Type                | Properties  | Description|
| ------------- |---------------------| ------------|------------|
| AkId          | Number              | Default: 1         | This is the column that links the items together from a multilingual standpoint. All language versions will have the same AkId. |
| AkLanguageCode| Single line of text | Max: Default value | The _ll_-_cc_ code for the language of the item, example en-us or fr-fr. |
| AkLanguageId  | Number              | Default: 1         | The language id code for the language of the item, example 1033 for English (US) or 1034 for Spanish (ES)  |


# Required List Columns
To make content apps multilingual enabled within interchange, the list that those content apps are connected to need to have certain data columns available in them. Specifically, there are 3 columns that are used to update a list to be multilingual aware.

> This is important information because if you need to make any manual updates to any lists that you have created for multilingual, this is the process that can be used.

There are 3 columns in the list (using the important dates_AK list as an example) required for multi lingual.

| FieldName     | Type                | Properties  | Description|
| ------------- |---------------------| ------------|------------|
| AkId          | Number              | Default: 1         | This is the column that links the items together from a multilingual standpoint. All language versions will have the same AkId. |
| AkLanguageCode| Single line of text | Max: Default value | The _ll_-_cc_ code for the language of the item, example en-us or fr-fr. |
| AkLanguageId  | Number              | Default: 1         | The language id code for the language of the item, example 1033 for English (US) or 1034 for Spanish (ES)  |

Using site creator, any list that is mapped to 

These are the 3 columns that are required to any list to make it multi lingual enabled.



