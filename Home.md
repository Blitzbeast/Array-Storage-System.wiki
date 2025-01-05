# **Introduction**
Welcome to the <ins>Array Storage System</ins> datapack's wiki, here we will explain how the datapack works and how to use it.
### What does it do ?
This datapack aims to simplify storage and manipulation of large or complex amounts of data, such as a custom items list, player-specific data in a multiplayer-compatible datapack or even 2d maps for a platformer game. This is done through the usage of storage arrays, the base functionalities of the system include :
- Array creation/deletion
- Safe data modification commands
- 5+ types of data queries
- Exception handling
- Version checking
- And more to come

These functionalities have been optimized to be as easy to use and run as fast as possible, as an example querying specific data in an array of 20000 elements takes around 4ms and only needs one command from the user.
### Quick introduction :
First you should know that the datapack has been split in two parts : first the `public` namespace, it contains all the functions you can use to interact with the datapack and your data, the other part is the `internal` namespace, which contains functions that you should never call manually, unless you have specific reasons to do so.

Starting from scratch, you only need to run two commands before being able to work with your custom array.

The exception system will detect most basic mistakes and stop the function, sending a message in the chat (unless you disabled exception broadcast).
## **Getting started**
Be aware that this tutorial is not fully compatible with version 0.1.0 since some functions changed.
### Step 1 : installing the datapack
When you first install this datapack a message should appear in chat, confirming that it has been correctly installed.

Since version 0.2.0, each time you replace it with a different version you will be redirected to the changelog and asked to confirm the update.
### Step 2 : setting up your first storage
To create a storage use the command `/function ass:public/action/create_array {name:"NAME", size:X, dataFormat:{DATA}}`

`DATA` can be whatever you want as long as it fits into a compound tag. Please be aware that arrays that have 200000 or more indexes can start causing issues.

If you need to delete or replace the array, use the command `/function ass:public/action/delete_array {name:"NAME"}`
### Step 3 : changing your data
You can *manually* change data in your array by using the command `/data modify storage ass:main root."NAME"[index].data."path to your data" ...` but doing so bypasses exception checking and is not recommend unless it is done for performance reasons.

The intended command to modify array data is `/function ass:public/action/change_data {array:"NAME", index:x, path:"PATH", value:VALUE}`
### Step 4 : data queries
There are several functions that lets you find elements matching the condition(s) you specified (they are listed under this text). You can access the result of a query by typing `/data get storage ass:query root.result`, it is a list that contains the index of all the elements that matched your query.

#### Query alive elements :
`/function ass:public/action/query/alive {array:"NAME"}`

Results will contain the index of all *alive* elements in the array.
#### Query dead elements : 
`/function ass:public/action/query/dead {array:"NAME"}`

Results will contain the index of all *dead* elements in the array.
#### Query elements matching data : 
`/function ass:public/action/query/all {array:"NAME", condition:{test:true}}`

Results will contain the index of all elements that contains the data specified in `condition`.
#### Query all inverted : 
`/function ass:public/action/query/not {array:"NAME", condition:{test:true}}`

Results will contain the index of all elements that does NOT contain the data specified in `condition`.
#### Query elements in range : 
`/function ass:public/action/query/range {array:"NAME", path:"PATH", min:x, max:y}`

Results will contain the index of all elements that that have `PATH` value between `min` and `max`. This query is way slower than the previous ones so use it wisely.