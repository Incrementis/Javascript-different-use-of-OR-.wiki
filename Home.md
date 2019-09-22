# Welcome to the Javascript-different-use-of-OR- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-mutable-data-and-prototypes-/wiki)|
[NEXT PROJECT  :arrow_forward: ](#)
***

It seems that the [logical operator or(||)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_Operators) in JS has functionalities which could be used in an interesting way.

An example follows:

```javascript

function myFunction(optional)
{
    
    var myDefaultValue = "I am the default";
    var which = optional || myDefaultValue;
    
    /*
        Explanation:
        Variable "which" will tkae the value optional if it is not false or
        else the value of "myDefaultValue"
    */
    console.log(which);
}

// All will output: "I am the default"
// This should mean that these are values which are converted as false
myFunction();       //undefined
myFunction(NaN);    //Not a number
myFunction(false);  //Bool
myFunction('');     //Empty string
myFunction("");     //Empty string
myFunction(null);   
myFunction(0);

// Outputs: "Hello World!"
myFunction("Hello World!");

```


## Content

The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-different-use-of-OR-/blob/master/wiki_images/Figure1.png)

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

STILL IN WORK!