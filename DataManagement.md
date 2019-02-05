> This documentation is for a much older version of `cornerstone-tools`. While it may still loosely apply, more recent information can be found at [https://tools.cornerstonejs.org](https://tools.cornerstonejs.org)

Tools often have data associated with them.  For example, a length measurement tool might need to keep track of the starting and ending [pixel coordinates](https://github.com/chafey/cornerstone/wiki/Pixel-Coordinate-System) of the length measurement and which [ImageId](https://github.com/chafey/cornerstone/wiki/ImageIds) it is associated with.  The cornerstone tools library addresses this by providing the following API functions to work with tool specific data:

***

The _addToolState_ api call is used to add tool specific data to the tool data context associated with an [enabled element](https://github.com/chafey/cornerstone/wiki/enabled-element)

`function addToolState(element, toolType, data)`

Parameters:
* element - the DOM element that has been [enabled](https://github.com/chafey/cornerstone/wiki/enabled-element) (DOM node)
* toolType - a unique string identifying this tool data.  This needs to be unique to avoid conflicts with other tools so consider using a GUID, project name or other strings as part of the toolType.
* data - a javascript object to add to the tool data context for this [enabled](https://github.com/chafey/cornerstone/wiki/enabled-element)

Returns: nothing

***

The _getToolState_ api call is used to get tool specific data for the tool data context associated with an [enabled element](https://github.com/chafey/cornerstone/wiki/enabled-element)

`function getToolState(element, toolType)`

Parameters:
* element - the DOM element that has been [enabled](https://github.com/chafey/cornerstone/wiki/enabled-element) (DOM node)
* toolType - a unique string identifying this tool data.  This needs to be unique to avoid conflicts with other tools so consider using a GUID, project name or other strings as part of the toolType.

Returns: a javascript object added previously via the _addToolState_ API  for this [enabled](https://github.com/chafey/cornerstone/wiki/enabled-element)

***

Note that the above API's can also be called by modules that are responsible for tool data persistence.  For example, a module that is restoring a DICOM GSPS object may call _addToolState_ to add the geometry objects in the DICOM GSPS object so the associated tools can display them.  Likewise, a module that is responsible for saving tool data to a DICOM Structure Report would call _getToolState_ to access the underlying tool data.  TODO: these apis depend on the enabled element which is probably not the right thing for persistence modules to work with.
