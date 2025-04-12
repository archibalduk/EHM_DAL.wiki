Integrating EHM DAL into your project simply involves copying a few files into your project folder and adding six lines of text to your project's *.pro* file:

## Step 1: Copying the files to your project
1. Create a new sub-folder called *lib* within the root of your project's folder; and then
1. Download the [latest release of EHM_DAL](https://github.com/archibalduk/EHM_DAL/releases) and extract the contents of the downloaded *.zip* into your *lib* folder.

You should now have two folders named *ehm_dal* and *qxlsx* located directly within your *lib* folder. So the folder paths will look like this:

```
[Your Project Folder]/lib/ehm_dal/
[Your Project Folder]/lib/qxlsx/
```

## Step 2: Updating your *.pro* file
Open your project in Qt Creator and open the project's *.pro* file within Qt Creator. The *.pro* file is located in the root folder of your project.

Add the following lines to the end of your *.pro* file:

```
include($$PWD/lib/ehm_dal/ehm_dal.pri)
include($$PWD/lib/qxlsx/qxlsx.pri)
```

***Note:*** you may need to clean your project via the *Build* menu in Qt Creator after updating your *.pro* file.

## Checking that integration was successful
Add the following to your project's code in order to check whether integration was successful:

```
#include "lib/ehm_dal/include/database/database.h"
#include "lib/ehm_dal/include/tables/abstract_table.h"
#include "lib/ehm_dal/include/tables/table_index.h"
```

And add the following to a function in your project (adjust the path in the example below to a *database.db* file of your choosing):

```
// NOTE: As a stylistic point, I generally use {} braces to initialise new variables rather than the more traditional = equals.
// E.g. auto db{ehm_dal::Database()}; rather than: auto db = ehm_dal::Database();
// This is largely personal preference albeit braces are considered better practice as a general rule. See https://stackoverflow.com/a/18222927/13513044
 
auto db{ehm_dal::Database()};
const auto result{db.read("C:\\Program Files (x86)\\Steam\\steamapps\\common\\Eastside Hockey Manager\\data\\database\\database.db")};

if(!result))
   return;

// Access the Nations table
auto nations_table{db.table(ehm_dal::tables::TableIndex::NATIONS)};

// Get an index to the Id column of the 37th entry/row in the Nations table
// Note: 0 = 1st entry, 1 = 2nd entry, etc (i.e. 36 = 37th entry)
auto id_index{nations_table->index(36, ehm_dal::column_data::ColumnData::Id)};

// Get an index to the Text/Name column of the 37th entry/row in the Nations table
auto name_index{nations_table->index(36, ehm_dal::column_data::ColumnData::Text)};

// Print (i) the table name, table id and row count and (ii) the selected Id and Text items to the console
// qInfo() is the function for printing to the console
// toInt() is used where the item is an integer
// toString() is used where the item is a text string
qInfo() << nations_table->name() << nations_table->columnCount() << nations_table->rowCount();
qInfo() << id_index.data().toInt() << name_index.data().toString();
```

Running the above code should result in the following being output to the *Application Output* pane in Qt Creator:

```
"Nations" 3 223
36 "Canada"
```