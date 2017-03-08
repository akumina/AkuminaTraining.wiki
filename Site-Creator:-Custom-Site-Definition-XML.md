#Custom Site Definition XML
We use xml files throughout our SampleSite to provide information about our site to the Digital Workplace Deployment App. Here we will go into detail about customizing them.

###ContentTypes.xml
We define the Content Types we want added to our site in the ContentTypes.xml file within the ContentTypes folder. Below is a sample ContentTypes.xml

```xml
<lists>
	<ContentType ID="0x01200200C25A08D46BE4487A86080142FBFED933" Name="AkuminaDiscussionBoardContentType" Group="Akumina Content Types" Description="Akumina Discussion Board Content Type" Inherits="TRUE" Version="0">
		<FieldRefs >
			<Field ID="{A6828C7D-6754-449A-AB5F-07105080D991}" Name=”AttachmentLinks” Type="Note" DisplayName="AttachmentLinks" Group="Akumina Content Types" Required="FALSE" ShowInEditForm="TRUE" ShowInNewForm="TRUE" />
			<Field ID="{2D33BCF0-F6B2-453D-97CD-BD3268967983}" Name=”ConfirmArchive” Type="Boolean" DisplayName="ConfirmArchive" Group="Akumina Content Types" Required="FALSE" ShowInEditForm="TRUE" ShowInNewForm="TRUE" />      
		</FieldRefs>
	</ContentType>
</lists>
```
Within the ContentType tag we have multiple attributes of note. The ID attribute is not only the unique identifier for the content type, but it the starting digits are a direct reference to a parent content type. In this case, we are inheriting from 0x012002, which is the SharePoint Discussion content type. The additional digits are random and are used for unique identification. The Name attribute designates the name of the content type. The Group attribute designates the group that the content type belongs to. The Description attribute designates the description associated with the content type. The Inherits attribute designates whether the content type inherits fields from its parent content type. The Version attribute designates the version number.

We nest the fields we are assigning to the content type within the FieldRefs tag. Each individual field is declared with a  Field tag and its attributes determine its properties. The ID attribute is a unique guid we assign to the field for identification. The Name attribute designates the internal name of the field. The Type designates the data type that we are assigning to the field. For more info on data types see the ListDefinitions section. The DisplayName attribute designates the name that will appear in the content type view in SharePoint. The Group attribute designates the group we are assigning the field to. The Required field designates whether or not SharePoint will require data to be entered into that field when an item is created in a list inheriting this content type. The ShowInEditForm attribute designates whether or not the field will appear when we edit list items in a list that inherits this content type. The ShowInNewForm designates whether or not the field will appear when we create new list items in a list that inherits this content type. The Fields will be stored as site columns underneath their assigned group.

###Lists.xml
We define the lists we want added to the site in the Lists.xml file within the ListDefinitions folder. Below is a sample Lists.xml file
```xml
<lists>
	<list name="SampleList_AK" templateID="104" contentType=”Akumina Sample Type” Enforce="TRUE" noCrawl="TRUE">
		<Field Name="Start_x0020_Date"  DisplayName="Start Date" Type="DateTime" Required="TRUE">
			<Default>[today]</Default>
		</Field>
		<Field Name="AnnouncementTitle"  DisplayName="AnnouncementTitle" Type="Text"  Required="TRUE" />
		<Field Name="Image" DisplayName="Image" Type="URL" Format="Image" Required="FALSE" />
		<Data>
			<Rows>
				<Row>
				  <Field Name="Title">Rogers, Sherk and Maffei taps new leadership in Nashua</Field>
				  <Field Name="AnnouncementTitle">Akumina taps new leadership in Nashua</Field>         
				  <Field Name="Image">{SiteUrl}/Images_AK/Office.jpg</Field>
				  <Field Name="Start_x0020_Date">8/22/2016</Field>
				</Row>      	
			</Rows>
		</Data>
	</list>
</lists>
```
In the sample we define one list. Within the list tag, the name attribute is the name of the SharePoint list to be created. The templateID property value is the list template used, in this case it is an announcement list (104). All list ids can be found at https://msdn.microsoft.com/en-us/library/microsoft.sharepoint.splisttemplatetype.aspx. The contentType attribute specifies the content type the list inherits from. If the list has a content type, it add the content type’s columns to the list. The Enforce attribute determines whether or not the Title field within the list must have unique values. The noCrawl attribute sets the NoCrawl property of the list.
```xml
<list name="SampleList_AK" templateID="104" contentType=”Akumina Sample Type” Enforce="TRUE" noCrawl="TRUE">
```
When we define fields we have multiple attributes to take into account. The Name attribute is what the field will be referred to internally, we will use the Name when adding data to the field. The DisplayName attribute is the name of the field will be in the List View. The Type attribute is the datatype of the field. The Required attribute is whether or not the field requires data when a new list item is created. A default value can be assigned to the field by included the <Default> tag. All list attributes can be found at https://msdn.microsoft.com/en-us/library/office/aa979575.aspx.

```xml
<Field Name="Start_x0020_Date"  DisplayName="Start Date" Type="DateTime" Required="TRUE">
	<Default>[today]</Default>
</Field>
```

We define default data within the <Data><Rows> tags. Each list item will be nested within a <Row> tag and data will be added to the necessary fields. When adding a data to a field we reference the field by its Name attribute.

```xml
<Data>
	<Rows>
		<Row>
		  <Field Name="Title">Rogers, Sherk and Maffei taps new leadership in Nashua</Field>
		  <Field Name="AnnouncementTitle">Akumina taps new leadership in Nashua</Field>         
		  <Field Name="Image">**{SiteUrl}**/Images_AK/Office.jpg</Field>
		  <Field Name="Start_x0020_Date">8/22/2016</Field>
		</Row>      	
	</Rows>
</Data>
```

