# Document Math

The idea of document math is simply that there is a narrow list of primitive transformations for documents, and that they are analagous to mathematical operations. However, in this case the nested dictionary structure is a sort of number, a super complex number.

Interesting questions about this structure would be, what is its dimensionality?  Take this structure.

```
{
  x: 7,
  y: 15,
  z: 4
}
```

This is a three dimensional point. If the values were intervals or variables, it would be some 1, 2, or 3 dimensional shape. For documents they are always set to values, that is, the leaf nodes are scalers, so they are points in some space. The space available in the structure above is one dimension for every stored value.

But what about this? 

```
{
  a: {
     m: 3.14,
     n: 2.72
  },
  b: 100,
  c: 500
}
```

Since `a` in an object that is two dimensional, what's the dimension involved there? Are those fractal dimensions.  Is `a`'s one dimension shared, so m and n have .5 dimensionality? I don't know fractal mathematics well enough but it seems like a fractal point.

The fact that our structures have lots of strings doesn't matter, per se, as they are big numbers, however, the semantics of what those strings are does matter, and further complicates the dimensionality, does it matter when you parse... it shouldn't matter if `x,y` is stored as a single value in a document. Luckily this isn't important at the moment but I would love to formalize this.

## Useful fundamental transformations

This is to store basic transformations that have come up or been desired in the past with this type of document class. 

* Flatten (supported) - Turns the data into a flat file where each value is represented with a key that is the dot notation, and a value that is the value.
  * Useful for diffs
* Translate with Translation Document - Given a document where key and values are the source key and the target key, translate the input document.
* Add - Patch one document into another
* Subtract - Remove one document from another, but what does it mean, subtracting the values, or removing the keys.  The value in the subtraction might
  have to be conditions or rules for making the subtraction.  This might not be useful without the formalization.
* Roll - Some documents have lists of objects that are properties. Instead of being regular properties there will be a list of objects with the property name and value. This is generally done to ensure the schema only supports particular properties. It's too bad, schema should probably allow a type of object with novel properties. At any rate, it would be useful to roll up such property lists into regular object properties since this is easier.

## Notes

This is a space for brainstorming on this aspect of document properties, and create a base set of recipe steps. Please add comments or edit with comment.




