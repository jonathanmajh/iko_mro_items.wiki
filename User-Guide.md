# First Start
This tool uses api-keys from Maximo to login, please contact Corporate Reliability to get your api-key. 
![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/12372e1e-1c34-4e1d-87a0-a03ab6067bb4)

Once you’ve received your api-key please enter it and click Login. The program might take up to 5 minutes to start, it is applying various optimizations to ensure searching is performant. 

The api-key is used to retrieve the latest item changes from Maximo automatically, you may choose to click Continue if you currently do not have network / Maximo access, but the Item information will be outdated. 

****Warning:**** Your api-key has the same permissions as your user account, please do not share your key with anyone else, since the changes they make will be under your name.

# Dark Mode
The tool comes with two built-in themes: dark and light mode. To toggle between them, click the toggle switch in the upper-right-hand corner. 

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/82e2183b-bc0e-4e8c-8c55-fb9edced5e7e)


# Searching for Items
# Uploading Items
## Single Upload
If you want to upload one item at a time, fill in all the fields under “Item Information”, except for “Item Number” (filling in this field is not necessary, as the app automatically detects the latest number).
Please ensure that you have selected the correct item type from the “Item Type (Series)” dropdown. Based on the selection, the generated item number will be different (selecting 9###### will generate the earliest number available that doesn’t start with 99 or 98.)
  
![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/9eeeba8f-439f-4f0b-a778-10065180e823)
![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/0b7c0ded-9974-4880-ba95-404d95e46e15)
> All required fields filled in.

Then click the “Upload Item” button. This will show a pop-up which will prompt you to confirm the upload.
![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/1ea8ffa8-b0f0-4714-87f5-b6d052bfbfd5)

Confirm all the details are correct and click upload item. If you wish to add more details, they can be added in the “Details” textbox. Once uploaded, a link will be generated and displayed in the bottom textbox. Clicking this link will take you to the Maximo page of the item.
### Known Issues:
#### Special Characters
At times, if the description has been copied from an excel sheet and pasted into the “Item Description” field, or if the description has special characters (e.g. &, “, %, ^, etc.) the item will fail to upload. In this case, try retyping the special characters, or please upload manually through Maximo. 
## Batch Upload
This feature is present under the “Batch Upload” drop-down.
### Formatting
In order to use the batch item upload feature, you will need to copy and paste from an excel sheet. There are several restrictions on the format of the excel sheet.
First and foremost, there are 5 required columns that must be present when you paste. Here is an example of a valid table format:

| Maximo | Description | Issue Unit | Commodity Group | GL Class |
| ------ | ----------- | ---------- | --------------- | -------- |
|        |             |            |                 |          |
|        |             |            |                 |          |

The headers must be present when you paste a table, otherwise the app will not upload the items. In addition, the names of the headers should be exactly the same as specified above, any typos will cause the upload to fail. 
In case you forget the required headers, clicking the “Copy Headers” will copy the headers to the clipboard, and will allow you to paste the headers into any excel document you like.
 
![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/2b9fe9d0-4475-4ba3-b67d-d1ea2ae69bc3)
> Copy Headers Button

Moreover, each row under the headers should contain the information of the item you want to upload. 
Here are some examples of valid tables:
| **Maximo** | **Description**                          | **Issue Unit** | **Commodity Group** | **GL Class** |
| ---------- | ---------------------------------------- | -------------- | ------------------- | ------------ |
|            | ROLL KIT,DRIVE,0.045",079596,MILLER      | EA             | 500                 | ERM          |
|            | ROLL,DRIVE,V-KNURLED,1/16",132955,MILLER | EA             | 500                 | ERM          |

> New Maximo #s will be generated for all the items.

| **Maximo** | **Description**                                      | **Issue Unit** | **Commodity Group** | **GL Class** |
| ---------- | ---------------------------------------------------- | -------------- | ------------------- | ------------ |
| 9129549    | REGULATOR,AIR,1"FNPT,5-125PSI,W/GAUGE,51.545,TOPRING | EA             | 409                 | ERM          |
| 9129550    | TAP,PIPE THREAD,2”NPT                                | EA             | 403                 | ERM          |
| 9813209    | PULLEY,TAKE-UP,3-1/2",DWG# K1-29-198-A2-D3           | EA             | 408                 | ERM          |
| 9813210    | PULLEY,DRUM,6-1/2",DWG# K1-29-198-A2-D2              | EA             | 408                 | ERM          |

> Existing items will be edited

The order of the columns doesn’t matter, and more columns can be added. If you choose to add more columns, do not use any of the above column names. This way, the program will ignore the additional columns.

Here are examples of invalid tables:

| **Maximo** | **Description**                     | **Issue Unit** | **Commodity Group** | **GL Class** |
| ---------- | ----------------------------------- | -------------- | ------------------- | ------------ |
|            | ROLL KIT,DRIVE,0.045",079596,MILLER |                |                     | ERM          |
|            | TAP,PIPE THREAD,2”NPT               | EA             | 403                 | ERM          |

> Here, the issue unit and commodity groups are empty for the first item, meaning this item will not upload. However, the second item will upload since the columns are filled completely.

| **Maximo** | **Description**                     | **Issue Unit** | **Commodity Group** |
| ---------- | ----------------------------------- | -------------- | ------------------- |
|            | ROLL KIT,DRIVE,0.045",079596,MILLER | EA             | 500                 |

> This table is missing the GL Class column.

If the “Maximo” column is filled in for an item, the program will update the existing item number with the specified info. If it is empty, the program will generate a new item number. The new item number will be displayed after the upload has been completed.
If the item’s description has “dwg” (lowercase or uppercase) in it, the program will assume that this is an IKO custom part, and it will use a 98-series number.
If the item’s commodity group is 490, and its GL class is PLS, a 99-series number will be assigned, as it is assumed this item will be a plant supply item.
Currently there is no way to manually assign an item series to an item.
After pasting the table, you can edit the table information by clicking on the cell you wish to edit.
### Uploading
Once the table has been pasted, it will appear like so:

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/ebd870b1-e4df-4d78-8094-0a3082a8887f)

If all information is correct, click “Upload Items”. 
On the right-most column of the table, you will see 1 of 5 icons for each item prior to and after clicking upload:

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/04231735-6a9f-49c3-9cdb-2e71141c1f95)
  the item is still pending upload. This means the “Upload Items” button has not been clicked. 

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/208521bf-0138-43e6-8dc5-ce507a5b9e2e)
   the item has failed to upload. Usually occurs when there are weird symbols in the item description, or if one of the fields is invalid (e.g. you specified a commodity group which doesn’t exist).

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/18933f92-606e-4e11-827b-017eda722309)
  the item upload was successful.

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/c7b82d1e-845d-404d-b5b9-50017ab642de)
  the item contains invalid information. Occurs when one of the required columns is empty.

![image](https://github.com/jonathanmajh/iko_mro_items/assets/57974336/538385f9-35a0-416e-9206-17fa893b68d0)
 the item is in the process of being uploaded.

Once the upload is finished, a link will be generated in the textbox just above the upload button. Clicking this link will take you to the Maximo website, where all the items that were uploaded can be viewed in a list format.


