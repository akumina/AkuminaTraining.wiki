# Table of Contents
1. [Introduction](#introduction)
2. [Edit View](#edit-view)
3. [Deploying](#deploying)

## Introduction

**Version: Akumina 3.4.0.0+**

The Akumina solution includes an Add Favorites capability. This can be easily reused via a few simple steps.

## Favorites_AK List

The my favorites data is stored in a list that get deployed by default by the system. This is the Favorites_AK list, which is present in core and foundation deployments.

| FieldName     | Type                | Settings  | Description|
| ------------- |---------------------| ------------|------------|
| Title         | Single line of text | *Required: Yes *Enforce Unique: No *Max Characters: 255 *Default Value: Text         | . |
| HyperLink| Multiple lines of text | Max: Default value | . |
| Open With  | Choice              | Required: No, Enforce Unique: No, Choices:Same Window
New Window  |   |

## Edit View

To have a entry 


    <a href="#" onclick="ShowAddFavoriteDialog();">