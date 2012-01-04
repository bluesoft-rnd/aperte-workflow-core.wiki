This step implementation is part of [[Report Step plugin] and provides means to generate documents using Jasper Reports template engine.
 

## Parameters

|**Parameter name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| reportName | String | True | | Name of the report that is going to be used. |
| defaultLocaleName | String | Fale | | Deprecated. |
| localeAttributeKey | String | False | java.util.Locale | The name of the process instance attribute that hold the locale definition. | 
| format | String | False | PDF | Generated report file format. Supported values: PDF, HTML, XLS, CSV. |
| locale | Locale | False | Locale.ENGLISH | Generated report file locale. It can be overwritten with _localeAttributeKey_ parameter. |
| encoding | String | False | Cp1250 | Generated report file encoding. |
| outputFileName | String | False | report.pdf | Generated report file name. | 
| mimeType | String | False | application/pdf | Report file MIME Type. Important for uploading inside the CMIS repository. |
| repositoryAtomUrl | String | True | | CMIS repository Atom URL. |
| repositoryUser | String | True | | CMIS repository user. |
| repositoryPassword | String | True | | CMIS repository password. |
| repositoryId | String | True | | CMIS repository id. |
| rootFolderPath | String | False | / | CMIS repository root folder path. This path should already exist inside CMIS repository. |
| subFolder | String | False | | CMIS subfolder name. If no value is given then no subfolder is going to be created and documents will be stored directly into process instance directory. |
| newFolderPrefix | String | False | | Prefix used when creating a folder dedicated to a process instance on CMIS. |
| popup | String | False | | Should the uploaded content be displayed by [[CMIS DocumentList Wiget]] as popup window. Allowed values are: ALWAYS, ONCE. If no value is given this won't be used. |



## Example

