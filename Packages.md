# General Package info

The Spellborn packages use a setup with the internal data structures which is almost the same as in Original UT2004 files.
This means that in the header there are some pointers and values giving the location for and the amount of entrys in the Import, Export and Nametable.
Most of the data follows the rules / definitions from the Acordero UT packages document.
[Direct link, use shorter link to see the rest of the Acordero website.](http://www.acordero.org/download/ut_package_file_format_pdf.zip)

One of the important things to remember is the use of the name 'none' this is for example used to signal the end of a propertys list or inside the data of classes.
Since the location of the 'none' word in the name table can vary, it's index value (Pointer value to it from within data) will not Always be the same.

One of the things I noticed in the Spellborn files is the fact that the name of 'DRforthewin' is used in a similar way as the none value.
In some packages I've seen both values, meaning that both namelabels have the same function.
During a rewrite action with my program I replace DRforthewin with none.

The rewrite action itself depends on what kind of data has to be processed since some parts contain index values that have to be corrected. This mainly is the case with static mesh data.
Another action that has to be done for a package rewrite is partly rewrite the header and relocate one of the tables to the end of the file.
Since inside the data blocks there are hard pointers it's not possible to shift the datablocks in position.
That's why I just copy one table to the end of the file and replace the header data with it's corrected content.

The whole rewrite action was needed to open the files in the standard Unreal 2004 editor and other tools like the Acordero UT Package tool. (The download link on Acordero's page seems bugged at the moment)

With this last tool I do a lot of experimenting to check how the data is formatted in the RAW format window.

One of the last things I noticed that each map file from the environment folder which is referenced by the complete universe file has one or more PlayerStart entry's which contain the spawn location for the important spots in the map file itself.

In the other page containing the world ID's I've placed a location where you end up on the right spot to walk around.


