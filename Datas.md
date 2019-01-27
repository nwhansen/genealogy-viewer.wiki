# Data Format

The Data file is a simple flat table. The support of Excel is simple to provide a simpler interface to interface with the data files.

There is a couple data layouts you can use, I will start with the simplest example.

The data file formats are:  
[Minimal Data Format](#Minimal-Data-Format)  
[Expanded Data Format](#Expanded-Data-Format)

## Minimal Data Format

The minimal data requires the columns in the following order, no header is required.  

| Individual Identifier | Gender Code (M/F) | Mother's Identifier | Father's Identifier | Attributes....|  
|---|---|---|---|---|

The attributes should be the attribute code one in each column, while there is no limitation on codes it is expected they will be short values (1-4 Characters). An example simple data file would look like:

|||||||
|---|---|---|---|---|---|
| 1 | M |   |   | SPT   |      |  
| 2 | F |   |   | PLN   | GEYE |  
| 3 | F | 1 | 2 | SPT   | BRNY |  

## Expanded Data Format

The expanded data set is a more verbose data format that allows you to specify both attributes code and descriptions as well additional data related to your population.

The file must start with a `Attributes Header` header or `Individual Header` to be considered an Expanded Data Format otherwise it is treated as the [Minimal Data Format](#Minimal-Data-Format)

### Attributes Section

The attribute section is an optional must come before the [Individual Section](#Individual-Section) are a Code and Description list that allows you to decipher the short codes that you used throughout the file.

The Attribute section has the following header

|Attribute Code|Attribute Description|
|---|---|

The attribute header is not Flexible and the Header Text must match exactly.  

An example attribute section is as follows:  

|Attribute Code|Attribute Description|
| --- | --- |
| GEYE| Green Eyes|
| BRNY| Brown Eyes|
| SPT| Spotted Hide|
| PLN| Plain Hide|

It is advised that after the attributes section you place a blank row to aid in readability between the two sections

### Individual Section

The individual section is nearly the same except that in expanded form it allows for more columns to be specified. Only the first two columns must be in a particular order. The required columns are: `Individual Code` and `Sex` those must be in the order listed and in the first two columns. After all headers the attributes section begins, it does not require a header and continues after all columns.

|Column Header | Column Description |
|---|---|
|Individual Code| The unique identifier for a given individual|
|Sex| The Sex Code Identifier for an individual "F"/"M" (blank defaults to female)|
|Father| The unique identifier for the father |
|Mother| The unique identifier for the mother |
|Birth Date| The birth date using your local short date format in the U.S. that would be MM/DD/YY |
|Death Date|The death date using your local short date format in the U.S. that would be MM/DD/YY |
| Attributes | Strictly cosmetic used to signify all columns after this are attribute identification |

An example file would be as follows, note that in the attributes section you may have blank spaces to create categories of attributes.

|Individual Code|Sex|Father|Mother|Birth Date|Death Date|Attributes||
|---|---|---|---|---|---|---|---|
| 5 | F | 2 | 1 | 05/21/01 | 07/30/10 | BRNY | |
| 4 | M | 2 | 1 | 05/21/01 | 08/01/09 | GEYE | PLN |
| 2 | M | | 3 | 02/10/98 | 06/12/05 |  | PLN|
| 1 | F | | | | 03/17/04 | BRNY | |
| 3 | F | | | | |  | SPT |

As demonstrated in this file the order of individuals is not important the system will track and manage updating of individuals. If there is inconsistences in the file the processing will stop immediately and an error displayed.  

## Examples

Expanded Data Format Example: [SampleExcel.xlsx](samples/SampleExcel.xlsx)