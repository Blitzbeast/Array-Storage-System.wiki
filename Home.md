# **Welcome to the Array-Storage-System datapack wiki**

This page will help you understand how to use the datapack.

IMPORTANT : this datapack has been made for minecraft Java 1.21 and up only, it will not work on earlier game versions.

Datapack performance : a generic type `all` query takes less than 1ms to run on a 1024 elements array, and rougly 12ms for a 20 000 elements one.

***

## Getting started :

In this pack, all functions the user is intended to use are located in the `ass:public` namespace. Manually calling a function from `ass:internal` will probably not work or brick your array.

The first thing you have to do to use this datapack is creating an array, to do so you use the following command

`function ass:public/action/create_array {name:NAME, size:SIZE, data:{DATA}}`

Please note that the DATA field must to be inside those `{}`.

You now have your first array located in the storage namespace `ass:main root.[NAME]`, if you ever need to get rid of it you can simply use the command

`function ass:public/action/delete_array {name:NAME}`

### Enabling/disabling elements :

For now you cant do anything with you newly created storage because on creation all elements are tagged "unused", to be able to put data in an array element you have to tag is as usable (populate) first with the command 

`function ass:public/action/populate {array:NAME, startIndex:X, lastIndex:Y}`

X and Y parameters mean you can populate the whole array at once if you want.

If you want to free some elements instead you can use the command

`function ass:public/action/kill {array:NAME, startIndex:X, lastIndex:Y}`.

To change the data of a given element you can use the command

`function ass:public/action/change_data {array:NAME, index:I, path:PATH, value:VALUE}`

It will change the value at the given path to whatever you decided.

### Queries :

Now its time to retrieve data from your array ! At version 0.1.0 there are 3 basic queries, they can all be called by using the same base command

`function ass:public/action/query/start {queryType:TYPE, array:NAME, resultsLimit:MAX, value:VALUE}`

and changing TYPE to one of the following :
- all : get a list of all elements with data matching VALUE, `ingoring ResultsLimit`. It is the fastest query in the system (can process a 20 000 elements array in 12ms).
- populated : get a list containing the indexes of all populated elements **(sorted backward)**.
- unused : get a list containing the indexes of all unused elements **(sorted backward)**.

!!! `VALUE` is inserted into curly brackets so it must be provided as a string of the format `"foo:bar"` instead of `{foo:bar}` !!!

You can access the results in the storage namespace `ass:query root.result`.