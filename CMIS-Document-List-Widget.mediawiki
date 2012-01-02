This widget allows user to submit or update files to pending BPM processes. 

=== Configurable parameters ===

Documents are stored in ''${rootFolderPath}/${newFolderPrefix}${ProcessInstance.internalId}/${subFolder}''.


====== repositoryAtomUrl ======

CMIS repository Atom URL.


====== repositoryUser ======

CMIS repository user.


====== repositoryPassword ======

CMIS repository password.


====== repositoryId ======

CMIS repository id.


====== rootFolderPath ======

CMIS repository root folder path. This path should already exist inside CMIS repository.


====== subFolder ======

CMIS subfolder name. If no name is given then no subfolder will be created and documents will be stored directly into process instance dir. 


====== newFolderPrefix ======

Prefix used when creating a folder dedicated to a process instance on CMIS. 


====== mode ======

Operation mode, possible values are ''simple'' and ''normal''. Simple mode allows only one document for every process instance, while normal mode does not enforce such a restriction.


====== hideMatching ======

Java regular expression used for excluding document from the document list. If document name matches the expression, it won't be shown.


====== required ======

Deprecated, not used.
