# Applies to
Digital Workplace 3.4 and above

# Overview
The Digital Workplace framework has an awareness of whether Multilingual is enabled. It is able to recognize what language the site is in and whether the site has additional languages available, and allows the user to select the language for the site, which tailors the experience to the site.

# UserContext Properties
The UserContext object has several properties related to multilingual, to assist a developer in determining the language of the user.

| Property| Description|Example|
| ------------- |---------------------|----|
| FallbackLanguageId | The id code for the fallback language of the user.  | 1033|
| LanguageCode| The _ll_-_cc_ code for the language of the user |en-us|
| LanguageId| The id code for the language of the user |1033|

These properties can be accessed via the following calls:

    Akumina.Digispace.UserContext.FallbackLanguageId
    "1033"

    Akumina.Digispace.UserContext.LanguageCode
    "es-es"

    Akumina.Digispace.UserContext.LanguageId
    1034

# ConfigurationContext Properties
The ConfigurationContext has several properties related to multilingual, to assist a developer in determining the site language(s).

| Property|  Description|Example|
| ------------- |---------------------| ------------|
| AreMultipleLanguagesVisible| Whether multiple languages are visible on the site (ie more than one is site visible).  | true   |
| DefaultLanguage| The default language of the current site. |direction:null<br/>fallbackLanguageId:null<br/>languageCode:"en-us"<br/>languageId: 1033    |
| IsMultiLingualEnabled|  Whether multilingual is enabled on the site.    | true   |
| SiteVisibleLanguages| An array of the languages that are marked as site visible.    |{<br/>direction:null<br/>fallbackLanguageId:null<br/>isActive:true<br/>isDefault:true<br/>isSiteVisible:true<br/>languageCode:"en-us"<br/>languageId:1033<br/>title:"English (U.S.)"<br/>}<br>{<br>direction:null<br>fallbackLanguageId:"1033"<br>isActive:true<br>isDefault:false<br>isSiteVisible:true<br>languageCode:"pt-pt"<br>languageId:2070<br>title:"Portuguese (Portugal)"  <br>}  |

These properties can be accessed via the following calls:

    Akumina.Digispace.ConfigurationContext.AreMultipleLanguagesVisible
    true

    Akumina.Digispace.ConfigurationContext.DefaultLanguage
    Object {languageId: 1033, languageCode: "en-us", direction: null, fallbackLanguageId: null}

    Akumina.Digispace.ConfigurationContext.IsMultiLingualEnabled
    true

    Akumina.Digispace.ConfigurationContext.SiteVisibleLanguages
    [Object, Object, Object]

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

These are the 3 columns that are required to any list to make it multilingual enabled.

# User Interface