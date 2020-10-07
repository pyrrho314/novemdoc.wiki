This is the basic origin of wanting to make this class.

1. Using python, the nested dictionary is super useful and generally efficient.
```
{
   popNam: "mom's husband",
   kids: {
      jane: true,
      sam: true,
   }
}
```
2. It's a general purpose data type I'll refer to as a *document*.
2. An annoyance is that when using this type of document:
   1. When setting and getting of individual values is a pain, you can't just use the languages notation in either python or javascript, because exceptions will be thrown.
   1. This can be solved using "dot" notation, which I noticed in Mongo first. Prior to that I had various ways to handle this situation.
3. **So far**: the idea is to use nested dictionaries, they're supported by the language as is, this is one of the useful things. 
   1. JSON as an encoding, or XML, are complete, so these objects are ready to send to functions, endpoints, databases, etc.,
   1. We don't want to interfere with that. Such operations are useful.
   1. _Therefore_ the object will contain the underlying nested dictionary, made entirely of built in values (numbers, strings, dict, array), ready to cheaply serialize or use without the help of the class. The class is efficient, but it's not that it has to be lightweight so much as "ejectable"... we don't want anything to require the document class, it's entirely a helper holding a nested dictionary.
4. It turns out the class is very useful for a lot of other features.
   * System decomposition and visualization, hooks in this document can record document processing events from every part of the 
     system that uses it.
   * Database Interaction, essentially a lightweight model for MongoDB type databases, but which maps to any data store.
   * Document Operations, for example, key maps that define how to transform a *document* from one schema to another, or 
     flattening documents so they are dictionaries one key deep, using dot notation keys. These can be picky, deep patches. These
     can be used to compare differences between two documents.
   * **Document decomposition and composition**: If you have a good schema for a high level document, then it's parts should cleave into
     subdocuments. NovemDoc type classes can take these parts and give them to subsystems for processing, and reassemble them using
     notations and dotkey addresses in the _ndoc area of documents and subdocuments. Note this ability is equivalent to the ability to
     split up and orchestrate processing work.

Let me conclude for now by saying when I was first using these structures, I could not put ALL data in them, I dealt with operations involving multiple large 250GB image data. This should still be the way they are thought of. In these cases these structures are still used, for at least the metadata needed by the control system, with URLs and references to the datasources for larger data sets. These documents are therefore in general the top level structure, with some being links to further data resources.

