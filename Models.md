#### Author
Field Name | Type | Description
------------ | ------------- | --------------
user | OneToOneField | One to One relationship to user table (any active user model defined in the django project)
is_trusted | BooleanField | Whether the author is trusted or not. If it is true, then the author can upload and publish it directly. If not, admin will check the uploaded resources and approve it.

Notes:
* Author row will be added after user uploads their first resource (symbol/style/svg). So, for every user, the first time they upload a resource, they will not be trusted and their resources will need to be approved by admin.

#### Category 
Category will be hierarchical using django-mptt module (https://github.com/django-mptt/django-mptt)

Field Name | Type | Description
------------ | ------------- | --------------
name | CharField | The name of a category (e.g Transportation, Health, Military, etc)
parent | TreeForeignKey | The parent of the category

Notes:
* Resource can have many categories. Category hierarchy could only be managed by admin.

#### Resource
This is an abstract model.

Field Name | Type | Description
------------ | ------------- | --------------
name | CharField | The name of the resource
author | ForeignKey to Author | The author of the resource
categories | TreeManyToManyField to Category | The categories of the resource
tags | TaggableManager | Tags specified by the author. Using django tag app
description | TextField | The description of the resource
rating | AnonymousRatingField | Using django rating app
created_on | DateTimeFIeld | Date and time the resource is uploaded
is_approved | BooleanField | Whether the resource  is approved/not
is_private | BooleanField | Default to False. If user sets this true, it won’t be displayed and available for other users.

#### Symbol
This model inherits Resource abstract model.

Field Name | Type | Description
------------ | ------------- | --------------
symbol_name | CharField | Extracted from uploaded XML
xml | TextField | The xml content of a symbol node
type | CharField | The type of the symbol or colorramp. If it’s symbol, the values could be:Marker, Line, Fill. If colorramps, the values could be: Gradient 
is_symbol | Property | Return true if it’s symbol. False if it’s colorrramp (derived from the type value)

Notes:
* To upload symbol(s), User submit a form with:
  * Name
  * An XML file (that could define multiple symbols)
  * Category (user choose defined category)
  * Tags (users type tags as they want)
  * Description
* One XML file could contain multiple symbols. All the extracted symbols from this XML (that defines multiple symbols) will have the same properties of name, category, tags, and description. Authors later could edit those properties if they want.

#### Styles
This model inherits Resource abstract model.

Field Name | Type | Description
------------ | ------------- | --------------
qml | FileFIeld | The location to the qml file
qgis_version | CharField | Extracted from QML. 
renderer_type | CharField | Extracted from QML’s rendered node’s type value.
min_scale | FloatField | Extracted from QML’s minimumScale value
max_scale | FloatField | Extracted from QML’s maximumScale value
min_label_scale | FloatField | Extracted from QML’s minLabelScale value
max_label_scale | FloatField | Extracted from QML’s maxLabelScale value
scale_flag | BooleanField | Extracted from QML’s hasScaleBasedVisibilityFlag
label_scale_flag | BooleanField | Extracted from QML’s scaleBasedLabelVisibilityFlag

Notes:
* To upload style, User submits a form with:
  * Name
  * QML style file
  * Description
  * Category (users choose defined category)
  * Tags (users type tags as they want)

#### SVG Markers
This model inherits Resource abstract model.

Field Name | Type | Description
------------ | ------------- | --------------
svg | FileField | The location to the SVG
is_authorized | BooleanFIeld | To confirm that the uploader is the author of the SVG or has the rights to share the icon

Notes:
* To upload SVG, User submits a form with:
  * Name
  * SVG file
  * Description
  * Category (user chooses defined category)
  * Tags (user types tags as they want)
  * Checkbox is_authorized
