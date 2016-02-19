This describes how to bulkload barcodes to specimen parts. Note that the barcodes you wish to assign must first be made into containers BEFORE you assign them to specimen parts. (See “Making Containers” page in How To Arctos). 

Use the Arctos drop-down menus to select Enter Data > Batch Tools > Parts >> Containers

This will bring you to a new page that allows you to download a CSV template that can be opened and edited in your favorite spreadsheet software.  Alternatively you can create your own file, but make sure it is saved in csv format (comma delimitated).  

Open the template, and fill in the fields as follows:

* OTHER_ID_TYPE - type the words “catalog number”

* OTHER_ID_NUMBER - this field requires the catalog number only (without the collection prefix)

* guid_prefix - indicate the collection prefix (e.g., NMU:Mamm) 

* PART_NAME - indicate the type of specimens (e.g., skull, skeleton, skin, etc.)

* PRINT_FG - this field is not required, but if it gives you trouble enter a 1 or 2 to comply

* NEW_CONTAINER_TYPE - indicate the type of container you will be assigning to the specimen in question (e.g., skin=tag, skeleton/skull=vial).

* BARCODE - indicate the barcode to be assigned to the container
  
Before uploading the excel file that has been created, one must delete the return space at the bottom of the text. This is done by opening the file in any text reading program, scroll down to the bottom of the file, delete the return space and save. Excel automatically adds this space and it is NOT compatible with Arctos.

Once saved the file can be uploaded, make certain there is a dialog window that saying “Success!”   
If there is no "Success" legend, you may wish to search for the specimens entered in Arctos to strat troubleshooting the issue. Here a few things to check for:   
* Make sure the specimen exists. Sometimes things get missed, if that is the case, delete this specimen from your excel file and re-upload it. (Make sure to keep a log of those specimens that are not entered in to Arctos).    
* Check to see what the specimen is categorized as. For example, one may think it is a “skin” while it is categorized as “study skin” or “flat skin”.    
* The container type might need to be changed. You can only use a container type category that exists within Arctos such as vial, tag, cryovial, etc.
* Re-upload the file, this time it should go through.    
   
How to Barcode One Individual Part:
* Begin on the search page and search for the specimen.   
* Once Arctos finds the specimen, click on it to go to its data page.   
* Click “Edit” in its parts section. (small blue “Edit” in upper right hand corner of box).   
* Go to the specimen’s part you will be assigning the barcode to and either type or scan the barcode into the field that says “Add to barcode”.   
* Be sure the barcode you are using is in the correct format (i.e. not  listed as a “specimen label” but rather as a vial, tag, box, etc).   
* Click “Save” at the bottom of the screen.
* You may now exit the editing pop up or exit out of the whole screen. 