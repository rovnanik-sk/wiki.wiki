* [Documentation](https://learn.microsoft.com/en-us/sharepoint/dev/sp-add-ins/working-with-folders-and-files-with-rest?source=recommendations#working-with-files-attached-to-list-items-by-using-rest)

* Header requires 2 parameters - <br>Authorization - Bearer token and <br>
                                  Accept - application/json;odata=verbose

* GET all item attachments : `https://_targetHost_/sites/_siteName_/_api/web/lists/GetByTitle('_ListName_')/items(_itemID_)/AttachmentFiles`
* GET specific item attachment : `https://_targetHost_/sites/_siteName_/_api/web/lists/GetByTitle('_ListName_')/items(_itemID_)/AttachmentFiles('_fileName_')/$value`
* POST item attachment : `https://_targetHost_/sites/_siteName_/_api/web/lists/GetByTitle('_ListName_')/items(_itemID_)/AttachmentFiles/ add(FileName='_fileName_')`
* POST requires in header X-RequestDigest...
* To get a RequestDigest - POST `https://_targetHost_/sites/_siteName_/_api/contextinfo`

