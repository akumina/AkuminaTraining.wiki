# Table of Contents
1. [Introduction](#introduction)
2. [Edit View](#edit-view)
3. [Deploying](#deploying)

## Introduction

**Version: Akumina 3.4.0.0+**

The Akumina solution includes an Add Favorites capability. This can be easily reused via a few simple steps.

## Pre conditions

To use the favorites, you will first need 2 things:
* A div with id="favorites-popup" - this is found in the default template /Style Library/DigitalWorkplace/Content/templates/Core/AdditionalMasterMarkup.html
* A custom list named Favorites_AK - The my favorites data is stored her and this list is automatically deployed in core and foundation sites.

## Opening the dialog

To call the Add Favorite dialog, you only have the call the **ShowAddFavoriteDialog** function. his can be done as part of a link, as shown below:

    <a href="#" onclick="ShowAddFavoriteDialog();">


## Reference: Favorites_AK List

| FieldName     | Type                | Settings  |
| ------------- |---------------------| ------------|
| Title         | Single line of text | *Required: Yes  |
| HyperLink     | Multiple lines of text | Plain text |
| Open With     | Choice              | Same Window, New Window  |

