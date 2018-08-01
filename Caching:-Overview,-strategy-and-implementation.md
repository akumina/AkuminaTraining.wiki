# Applies to
Akumina Foundation 3.4 and above

# Overview
The Akumina framework has a built in caching subsystem that is used in the front end framework. This article will detail how caching is used inside Akumina, the strategy surrounding using the cache, and the implementation of caching in your own widgets.

> Note, this deals exclusively with front end caching; in other words, how components within JavaScript cache data and other objects.

# Technical details
For front end caching of widget data, views, etc., Akumina uses a feature of modern browsers called the **localStorage**. This is a persistent client side cache, that is used to store data. You can read more about the localStorage at the developer.mozilla.org [documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage).

Since localStorage cache does not have the concept of expiration, we additionally leverage a wrapper component that provides this capability. So in this way we provide a timed caching mechanism that is used throughout the framework.



# Caching levels

| FieldName     | Type                | Properties  | Description|
| ------------- |---------------------| ------------|------------|
| AkId          | Number              | Default: 1         | This is the column that links the items together from a multilingual standpoint. All language versions will have the same AkId. |
| AkLanguageCode| Single line of text | Max: Default value | The _ll_-_cc_ code for the language of the item, example en-us or fr-fr. |
| AkLanguageId  | Number              | Default: 1         | The language id code for the language of the item, example 1033 for English (US) or 1034 for Spanish (ES)  |

# Language Neutral List
![Language Neutral List](https://akumina.azureedge.net/wiki/training/images/multilingual/multilingual_languageneutrallist.png)

By default, when multilingual is on, the framework assumes all Lists and Libraries to be multilingual. If a list is not multilingual, then it is possible to override the setting by adding the list name to the **Language Neutral List** property in the site creator.

# UserContext Properties
The UserContext object has several properties related to multilingual, to assist a developer in determining the language of the user.

| Property| Description|
| ------------- |---------------------|
| FallbackLanguageId | The id code for the fallback language of the user.  | 
| LanguageCode| The _ll_-_cc_ code for the language of the user |
| LanguageId| The id code for the language of the user |

These properties can be accessed via the following calls:

    Akumina.Digispace.UserContext.FallbackLanguageId
    "1033"

    Akumina.Digispace.UserContext.LanguageCode
    "es-es"

    Akumina.Digispace.UserContext.LanguageId
    1034

# ConfigurationContext Properties
The ConfigurationContext has several properties related to multilingual, to assist a developer in determining the site language(s).

| Property|  Description|
| ------------- |---------------------|
| AreMultipleLanguagesVisible| Whether multiple languages are visible on the site (ie more than one is site visible).  | 
| DefaultLanguage| The default language of the current site. |
| IsMultiLingualEnabled|  Whether multilingual is enabled on the site.    | 
| SiteVisibleLanguages| An array of the languages that are marked as site visible.    |

These properties can be accessed via the following calls:

    Akumina.Digispace.ConfigurationContext.AreMultipleLanguagesVisible
    true

    Akumina.Digispace.ConfigurationContext.DefaultLanguage
    Object {languageId: 1033, languageCode: "en-us", direction: null, fallbackLanguageId: null}

    Akumina.Digispace.ConfigurationContext.IsMultiLingualEnabled
    true

    Akumina.Digispace.ConfigurationContext.SiteVisibleLanguages
    [Object, Object, Object]

# Generic List Widget
Using the generic list widget is the same as in non multilingual; the control knows whether or not it should be in language aware mode.

> See the Language Neutral List section for how to exclude a list from being considered multilingual.

# References
* [Caching: Modifying Site Caching](https://github.com/akumina/AkuminaTraining/wiki/Caching:-Modifying-Site-Caching)
* [Caching: Modifying Widget Caching Settings](https://github.com/akumina/AkuminaTraining/wiki/Caching:-Modifying-Widget-Caching-Settings)