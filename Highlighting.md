# Highlighting On the Graph

The Application attempts to highlight individual to make it clear to who you may be interested in looking further into or who might be of value to examine farther.

I will be referencing the following images to explain various colors, you can change the colors in the Global Highlighting setting which can be found here:

![Global Highlighting File Menu Position](images/MxpuqQpBxK.png)

## Reference Graphs

### Graph One

![Graph One](images/aokAfGBkfV.png)

### Graph Two

![Graph Two](images/uIlF3iZxnr.png)

## Coloring Rules

This Section describes how the graph color is generated, colors listed are for Default Settings. However the this can be used as a reference to understand why an individual is shown in a given color

By default the application will highlight individuals that have an attribute of interest in a **Yellow Green** as seen on [Graph One](#Graph-One) Individual 4. Parents of the individual will be marked **Cyan** [Graph One](#Graph-One) Individual 2. If any individual is a founder they will be marked **Indian Red** as [Graph One](#Graph-One) Individual 1, unless they are a founder of interest then the will be highlighted in **Hot Pink** [Graph One](#Graph-One) Individual 3. Individuals will be marked as **Beige** [Graph One](#Graph-One) Individual 5 or [Graph Two](#Graph-Two) Individual 5 by default if they are not otherwise of note.

The highlight order rules are as follows:

1. Interested Colors
   1. Founder Highlight Color is an example of "Interested Color"
   2. Interested Attribute
2. Founder Color
3. Context Colors - When you click on an Individual
   1. Direct Children
   2. Nearest Founder(s)
4. Attribute Highlighting

As mentioned in the list you can click on an individual and it will perform some basic context highlighting. Direct Children of the selected individual will be colored **Orange**. The nearest founder(s) will be colored **Hot Pink** and the parents will be colored **Lavender**.

### Graph One Color Explanation

Beginning at the top of the graph we will explain why each individual is colored the way they are. For reference we are using the [Sample Excel.xlsx](samples/SampleExcel.xlsx) We have selected Green Eyes & Spotted Hide as attributes to highlight. (GEYE, SPT). When Prompted we selected "Show Relatives" checkbox and left the value at one

Individual 3: They are a founder in the file (no parents) and they have the Spotted hide giving them the color "Hot Pink"  
Individual 2: They do not have an attribute of interest (they only have a Plain Hide.) *However* they are the parent of Individual 4 who does have an attribute of interest, so they are considered an *Parent of Interest* and are highlighted in **Cyan**.  
Individual 1. They do not have an attribute of interest (They only have Brown Eyes.) *However* they are a founder giving them a color of **Indian Red**  
Individual 4: They have an attribute of interest (Green Eyes), they are *not* a founder so they are highlighted **Yellow Green**
Individual 5: They do not have an attribute of Interest (They only have Brown Eyes) they are not the parent of an individual of interest. They are also not a founder. Meaning they are colored **Beige**
