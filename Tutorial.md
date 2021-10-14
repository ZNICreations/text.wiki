Tutorial
=========

The following will contain usage examples on how the API in text works.


First steps
===========
### Creating displays

You may (and should) use the included "FURWARE display creator" to have a perfectly aligned grid of display prims automatically created for you. Every prim will be automatically assigned a special object name that is used internally by the text script so that it knows how to order them correctly, independently of the link order.

Creating a display is simple:

* Rez the display creator on a parcel where you have sufficient permissions.
* Touch the creator object. A dialog appears where you can set some parameters of the new display:
  * A name for the display. You will use this name to identify which display you wish to manipulate when using multiple displays within one linkset.
  * The number of rows and columns of the display (the columns are counted in prims here, not in characters).
  * The number of faces per prim. There are mesh prims from 1 to 8 faces available. Generally speaking, using more faces per prim is more efficient.
* When you're happy with the settings, click "Create" to start rezzing the prims. Link them to your creation as appropriate.


### Setup and initialization

When you have created your display(s) and linked them together in your creation, simply put a single copy of the FURWARE text script into the linkset. Only a single copy of the text script is required for handling multiple display sets within a linkset. The script does not have to be in the root prim.

Important hint:

You may wish to send some initial commands to the text script as soon as its initialization is done. A reset of the text script may happen in a number of cases:

* The script was just put into the object.
* The object in which the script resides was shift-copied.
* The linkset has changed (then the script needs to search for display prims again).
* The script was reset manually (for instance using the "fw_reset" command).

In order to know when exactly the script is ready to take commands, it sends a link message to the whole set with the "id" parameter set to "fw_ready". It is good practice to watch for these messages and send your initialization commands when receiving this message. Your code could look something like this: 
```lsl
link_message(integer sender, integer num, string str, key id) {
    if (id == "fw_ready") {
        llOwnerSay("FW text is up and running!");
 
        // Start sending some initialization stuff.
        llMessageLinked(sender, 0, "c=red",        "fw_conf");
        llMessageLinked(sender, 0, "Default text", "fw_data");
 
        // ...
    }
}
```

Tutorial
=========
### Preparations

Let's first prepare a small framework that you can use to try out the examples in this tutorial. It may be convenient to reset the FURWARE text script each time you make changes to the controller script to start with a freshly initialized script so that settings made in previous runs won't interfere. You can use the following snippet as a starting point: 

```lsl
default {
    state_entry() {
        // Reset the FURWARE text script.
        llMessageLinked(LINK_SET, 0, "", "fw_reset");
    }
 
    link_message(integer sender, integer num, string str, key id) {
        // The text script sends "fw_ready" when it has initialized itself.
        if (id == "fw_ready") {
            // Here you can try out your commands.
 
 
        }
    }
}
```


### Single display set

Let's first consider the simplest case. As a concrete example, let's assume that we have created a display consisting of 3 by 4 prims, each of them having 8 faces. Here's a schematic representation of our display: 

![](https://d1yjxggot69855.cloudfront.net/images/a/aa/FURWARE_text_single_example_0.png)


We first take look at the two most important commands of FURWARE text, namely "fw_data" for setting text and "fw_conf" to control style preferences (text color, alignment, font, etc.). Setting the text is done like so: 

```lsl
llMessageLinked(LINK_SET, 0, "This is some example text", "fw_data");
```

This will yield: 

![](https://d1yjxggot69855.cloudfront.net/images/0/00/FURWARE_text_single_example_1.png)

Similarly, setting the text color to blue and the alignment to centered is done using the following call: 

```lsl
llMessageLinked(LINK_SET, 0, "c=blue; a=center", "fw_conf");
```


Combined with the previous "fw_data" call, the display now looks like this: 

![](https://d1yjxggot69855.cloudfront.net/images/9/9f/FURWARE_text_single_example_2.png)


### Multiple display sets

A single FURWARE text script can handle multiple display sets within a linkset. Let's consider the following example consisting of three sets named "Alpha", "Beta" and "Gamma": 

![](https://d1yjxggot69855.cloudfront.net/images/b/b1/FURWARE_text_multi_example_0.png)


If we use the same two lines of code for setting the text and style as in the single-set case, **all sets** will use the **same** settings. So using the code 

```lsl
llMessageLinked(LINK_SET, 0, "This is some example text", "fw_data");
llMessageLinked(LINK_SET, 0, "c=blue; a=center", "fw_conf");
```

will yield 

![](https://d1yjxggot69855.cloudfront.net/images/4/4b/FURWARE_text_multi_example_1.png)

Now the question arises how to set text and styles for the **individual **sets independently. This is where the **names **of the display sets that we have specified when we created the displays come into play. The last parameter of the llMessageLinked()-call needs to be modified. For instance, for setting the text and style of the set "Beta", instead of writing "fw_data" and "fw_conf" we specify the set name by writing **"fw_data : Beta"** and **"fw_conf : Beta"**: 

```lsl
llMessageLinked(LINK_SET, 0, "Only for set Beta", "fw_data : Beta");
llMessageLinked(LINK_SET, 0, "c=red", "fw_conf : Beta");
```

Again combining these lines with the previous code, this will yield: 

![](https://d1yjxggot69855.cloudfront.net/images/c/c7/FURWARE_text_multi_example_2.png)