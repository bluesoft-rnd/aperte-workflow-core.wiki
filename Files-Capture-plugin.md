Files Capture plugin allows to perform a set of automated actions on Aperte Workflow processes. Each action is stored as separate rule and executed as part of bigger configuration. 


## Plugin capabilities

* Performing actions on tasks inside running processes.
* Storing local files as process attachments inside any document repository that supports [CMIS](http://en.wikipedia.org/wiki/Content_Management_Interoperability_Services) standard.


## Plugin downloads

The plugin source code can be obtained from its Aperte Workflow [github repository](https://github.com/bluesfot-rnd/aperte-workflow-core/tree/master/plugins/files-capture/).

Compiled version can be downloaded with Aperte Workflow Bundle from [sourceforge repository](http://sourceforge.net/projects/aperteworkflow/).


## Plugin installation

Copy the plugin jar into your existing Aperte Workflow installation. Place it into bundle installation directory. If not changed in PluginServlet init parameters it should be either _${aperte.workflow.home}/osgi-plugins_ or _${liferay.home}/osgi-plugins_.


## Plugin configuration 

### Database configuration

Plugin runtime configuration is based on following database tables. Because the plugin uses Hibernate as DB abstraction layer the types of the fields were listed as Java types.

#### pt_files_checker_config

|**Column name**|**Type**|**Required**|**Default value**|**Description**|
|:--------------|:-------|:-----------|:----------------|:--------------|
| id | Long | True | | Primary key |
| automaticUser | String | True | | Name of the user that will be visible as the author of all performed operations. It does not have to be an existing user. |
| filesProperties | String | True | | Root runtime directory for the plugin. All subdirectories inside this directory are going to be evaluated. Any normal file is going to be deleted. |

#### pt_files_checker_rule_config

Documents are stored in _${rootFolderPath}/${newFolderPrefix}${processCode}/${subFolder}/_ inside CMIS repository.

|**Column name**|**Type**|**Required**|**Default value**|**Description**|
|:--------------|:-------|:-----------|:----------------|:--------------|
| id | Long | True | | Primary key |
| configurationId | Long | True | | Foreign key on _pt_files_checker_config.id_ |
| folderAttributeName | String | True | cmisFolderId | Under which process attribute a CMIS folder ID for the documents is stored. Use of this attribute is suggested only when process uses a single CMIS folder (without subfolders). |
| lookupRunningProcesses | Boolean | False | | Lookup running processes. The running process is looked up using email subject (with removed tokens provided by _subjectRemovables_ attribute, removed whitespaces and uppercased) matched to _ProcessInstance.keyword_.|
| newFolderPrefix | String | False | pt_ | Prefix used when creating a folder dedicated to a process instance on CMIS. |
| processIdSubjectLookupRegexp | String | True | | When _processIdSubjectLookupRegexp_ is defined and matched and also matching process has been found and matches field _processStepName_. This action will be performed on the process, propagating further its execution.<br/>The regexp should contain one grouping, which will allow the engine to extract _ProcessInstance.externalKey_.<br/>The process to be propagated further has to be waiting in a task in a special task. |
| processTaskName | String | False | | The name of the task. Must match _BpmTask.taskName_. |
| repositoryAtomUrl | String | True | | CMIS repository Atom URL. If not provided, email attachments are ignored and not stored in CMIS. | 
| repositoryId | String | True | | CMIS repository ID. |
| repositoryUser | String | True | | CMIS repository user. |
| repositoryPassword | String | True | | CMIS repository password. |
| rootFolderPath | String | False | | CMIS repository root folder path. In this root folder, a folder with process name and prefixed with _newFolderPrefix_ is created. In this folder, a sub-folder with a name _subFolder_ is created and email attachments are stored there. If the folders on the path do not exist, the mechanism attempts to create them. |
| runningProcessActionName | String | False | | When _processIdSubjectLookupRegexp_ is defined and matched and also matching process has been found and matches field _processStepName_. This action will be performed on the process, propagating further its execution.<br/>The process to be propagated further has to be waiting in a task in a special task. | subFolder | String | False | | CMIS subfolder name. |


## Sample configuration

```sql
INSERT INTO PT_FILES_CHECKER_CONFIG
            (ID,
             AUTOMATICUSER,
             FILESPROPERTIES)
VALUES      (92999931,
             'test',
             '/D:/Aperte/tmp');

INSERT INTO PT_FILES_CHECKER_RULE_CONFIG
            (ID,
             CONFIGURATION_ID,
             FOLDERATTRIBUTENAME,
             LOOKUPRUNNINGPROCESSES,
             NEWFOLDERPREFIX,
             PROCESSIDSUBJECTLOOKUPREGEXP,
             PROCESSTASKNAME,
             REPOSITORYATOMURL,
             REPOSITORYID,
             REPOSITORYUSER,
             REPOSITORYPASSWORD,
             ROOTFOLDERPATH,
             RUNNINGPROCESSACTIONNAME,
             SUBFOLDER)
VALUES      (92999932,
             92999931,
             'cmisFolderId',
             TRUE,
             'my_',
             'process_(.*)',
             'REVIEW_SUBMISSION',
             'http://localhost:12080/alfresco/service/cmis',
             'bbb7e169-b1c5-4680-bb73-2e38f99432ee',
             'admin',
             'alfresco',
             'my_dir',
             '',
             'aw_process');
```

This configuration takes _D:/Aperte/tmp_ as plugin runtime root directory. 

Plugin expects subdirectories with names that contains process identification value e.g. _process_${ProcessInstance.internalId}_ or _process-${ProcessInstance.externalKey}_ inside it's runtime root directory. Inside any of mentioned subdirectories one can put any files that should be stored to CMIS repository. 

However no files are going to be processed, if there is no _.finish_ file inside this directory. After uploading to CMIS repository all files are going to be deleted.


## Known limitations

Please do note that on file system with journaling, e.g. NTFS, files may end up not being deleted after uploading to CMIS. This can result in CMIS runtime exception. 

