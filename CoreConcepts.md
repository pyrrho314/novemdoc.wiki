## Key Concepts Of NovemDoc
![NovemDoc Basics Diagram](https://github.com/pyrrho314/novemdoc/blob/development/docs/NovemDocBasic.png | width=50%)
### Data and MetaData

* The "document" is a nested dictionary managed by NovemDoc, it's `dict` or `data`.
* The `dict` should have only members 'ready to serialize' by the language itself. This concept can be stretched a bit if 
  you use serializers for special objects. However, this behavior should be in a NovemDoc subclass
* NovemDoc can store document related metadata in the _ndoc property in the root document 
* Documents can have sub-documents, and NovemDoc may also store metedata in _ndoc children in these subdocuments. 

### Decomposition and Recomposition

* NovemDoc will help with decomposition.
  * Caller asks for subdocument by key
  * Document is returned, `fromLocationKey` is saved in subdocument for re-composition, use default doctype if none set (`docFragment`(?))
  * delete source option: remove decomposed object
  * copy data option: do deep copy (safest default) or return "internal" object from within the high level document.  
    Note, in this case, recomposition is not needed, the caller will be working on the high level documents sub-structure in-place. 
    Therefore, in this case the caller must be careful, since other routines might have asked for the same subdocument. Again, ordering
    in the execution of routines is not known to routines themselves. Any cooperative schema using shared data needs to be 
    respected throughout all steps running simultaneously.
* NovemDoc will help with recomposition
  * Using `fromKey` parts can be recomposed.
* Purpose:
  * Document decomposition allows sending parts of the document to different processes, i.e. a document describing a large computer system
    to be audited can be broken into parts so different routines can check different aspects of the system being described, some being
    IP related, some firewall related, some might require a ping contact, or access some further data store. 
  * Document recomposition allows putting the high level document back together.
  * **Note**: Decomposing a document for work like this is 100% equivalent to job scheduling. That is, decomposing the high level document
    is an orchestration task. "Sub documents" can be reduced in-process, but also sent to distributed services for processing. The
    reduction routines recieving subdocuments don't require access to the high level document.
  * **Note**: in order to have a schema that is decomposable, it has to be normalizable (even though the document is not normalized
    already, in general, and we would not nec want it to be). Ensuring decomposibility is a good design constraint to create clean
    high level document schema.

### Document Transformation
* Basic translation from one schema to another with NovemDoc conceptually involves "key maps".
* A key map is a shallow hash where keys are the dot notation key to a piece of data in the source document, and the values
  are dot notation keys in the target document.
* The transformation simply runs through all keys, reads the value, puts the value. Note this is subject to ordering problems
  if keys are not ordered (python basic dict) if there is key collision (one value points to an object the other value is within).
* This basic transformation should be created using the recipe system.
* Diffs can be calculated, there should probably be preperation for other types of steps that work with general keymap based transformations.

### Recipe System

* The recipe system is essentially NOT a part of NovemDoc.  It USES NovemDoc as a general purpose data encapsulation, so steps
  that work on similar documents can share them, obviously, steps are inherently dependent on a particular input document type
  or types. 
* A base system of Recipes is in the `novemdoc` repo to provide the seed for having tools for making steps and helping steps
  interoperate.
