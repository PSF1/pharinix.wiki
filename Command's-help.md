# Command's list

## Package path 'bin/'

### Command `addBooting`

Description

Add a command, with parameters, to the boot process. This will executed with each user petition.

Parameters

* `string` / `cmd`: Command to execute
* `string` / `parameters`: Post string to put in the command.
* `integer` / `priority`: Priority of execution.


Responses

* `string` / `uid`: Unique ID to we can delete the boot command.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `batch`

Description

Execute a serial of commands. The output of a command will be the input parameters of the next command. Always call to captureEndAll at the end.

Parameters

* `array` / `starter`: Array of parameters to merge at the start.
* `array` / `commands`: Array of commands and default parameters. This parameters, if any, will be merged with de output of previous command, with priority to this, and passed how combined parameters. Ex, [['nothing' => 'ignoredparam1=A&ignoredparam2=B'], ['nothing' => 'ignoredparam1=A&ignoredparam2=B'], ...]. If you pass how command '#clean' then batch clear the merged output.
* `string` / `echoed`: If is empty or not define the output will out in response, else will be passed how parameters to the command in this parameter. Ex: 'echoed' => 'echoJson' will echo to the browser a json representation of the response.


Responses

* `args` / `any`: The final response of the batch.
* `boolean` / `ok`: If error is set to FALSE, else will be unset.
* `string` / `msg`: If error is set to the error message, else will be unset. 
* `string` / `error`: If error is set to a string with the command and her input parameters, else will be unset.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `captureEnd`

Description

If any, capture the actual echo buffer and return.

Responses

* `string` / `buffer`: The string captured.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `captureEndAll`

Description

Ensure that all the echo buffer are close ignoring her contents.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `captureStart`

Description

Start a echo buffered capture. The capture methods have control about stack of calls, please execute 'captureEndAll' to ensure that all this buffers are closed.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `chmod`

Description

To change permission of command that is owned by you. To execute commands only Execution is considered.

Parameters

* `string` / `cmd`: Command that you need change permission.
* `integer` / `flags`: Integer with the new permissions.


Responses

* `boolean` / `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `chown`

Description

To change owner, and/or group, of the command.

Parameters

* `string` / `cmd`: Command that you need change ownership.
* `string` / `owner`: Mail of the user or ID of the new owner. If it's null, or it is not set, command don't change it, to set  to root you must value how 0, zero.
* `string` / `group`: Title or ID of the group. If it's null, or it is not set, command don't change it, to set  to root you must value how 0, zero.


Responses

* `boolean` / `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `curlGetFile`

Description

Download a remote file from a HTTP or HTTPS URL. (Requires cURL installed in PHP.)

Parameters

* `string` / `url`: URL of the file to download.


Responses

* `booelan` / `ok`: TRUE if the download is OK.
* `string` / `msg`: If download error this contains the error message.
* `file`: If download ok, contains the downloaded file path. Please remove the temporal file when finish with it.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delBooting`

Description

Delete a command from boot process.

Parameters

* `string` / `uid`: Reference ID of the boot command.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `echoJson`

Description

Echo to browser the JSON representation of parameters, try to change the HTTP header to Content-type: application/json.

Parameters

* `args` / `some`: It can receive any amount of parameters.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `echoText`

Description

Echo to browser the print_r() representation of parameters, try to change the HTTP header to Content-type: text/plain.

Parameters

* `args` / `some`: It can receive any amount of parameters.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getBlocksFromTemplate`

Description

Parse a page template and return her blocks places.

Parameters

* `string` / `page`: XML page to parse


Responses

* `array` / `blocks`: Array of blocks places.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getCommandHelp`

Description

Command's help as array.

Responses

* `array` / `help`: Help grouped by bin path. array('bin/html' => array...)


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getCommandList`

Description

Command's list as array filter by startby parameter.

Parameters

* `string` / `startby`: Filter by start of command name.


Responses

* `array` / `commands`: Result list


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getRegisteredHooks`

Description

Get info about registered hook handlers.

Responses

* `array` / `hooks`: Hooks list.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `getVersion`

Description

Return Pharinix version.

Responses

* `string` / `version`: Pharinix version.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `goHome`

Description

Redirect the browser to home.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `listBooting`

Description

Get a list of commands from boot process.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `localSQLExec`

Description

Do a direct query to the local data base. IMPORTANT: This command is so dangerous !! Protect it with restrictive permissions, only root must execute it.

Parameters

* `string` / `sql`: Query.


Responses

* `array` / `recordset`: Array with results.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `man`

Description

Get help about a command how array. Ex. man ('cmd' => 'man'). Get this help.

Parameters

* `string` / `cmd`: The command to query.


Responses

* `array.` / `help`: The help array.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `modGetPath`

Description

Get the instalation path of a module.

Parameters

* `string` / `name`: Module name.


Responses

* `string` / `path`: Module path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `modGetVersion`

Description

Get the version of a module.

Parameters

* `string` / `name`: Module name.


Responses

* `string` / `ver`: Module version.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `modInstall`

Description

Install a module.

Parameters

* `string` / `path`: Optional path where install the module, relative to Pharinix root path. If not defined the default path is 'usr/'
* `string` / `zip`: Path to the ZIP file with the new module.


Responses

* `booelan` / `ok`: TRUE if the installation is OK.
* `string` / `msg`: If install error this contains the error message.
* `string` / `path`: If install ok contains the install path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `modInstalled`

Description

List installed modules. Only root can read the list from the database.

Responses

* `array` / `modules`: List of modules.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `modInstallFromGitHub`

Description

Install a module from GitHub project, it must be from a tag release ZIP file. (Requires cURL.)

Parameters

* `string` / `path`: Optional path where install the module, relative to Pharinix root path. If not defined the default path is 'usr/'
* `string` / `url`: URL of the module's GitHub ZIP file.


Responses

* `booelan` / `ok`: TRUE if the installation is OK.
* `string` / `msg`: If install error this contains the error message.
* `string` / `path`: If install ok contains the install path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `modUninstall`

Description

Remove a module.

Parameters

* `string` / `name`: Slugname of the module to uninstall.


Responses

* `booelan` / `ok`: TRUE if the uninstallation is OK.
* `string` / `msg`: If uninstall error this contains the error message.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `newID`

Description

Return a new unique ID as string.

Responses

* `string` / `id`: The new unique ID string.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `nothing`

Description

Nothing to do

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `queryDB`

Description

Do a direct query to a data base. IMPORTANT: This command is so dangerous !! Protect it with restrictive permissions, only root must execute it.

Parameters

* `string` / `host`: DB host name.
* `string` / `name`: Database name.
* `string` / `user`: Username.
* `string` / `pass`: Password.
* `string` / `sql`: Query.


Responses

* `array` / `recordset`: Array with results.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `registerDebug`

Description

Return the content of the commandDriver register.

Responses

* `array` / `val`: The commandDriver register array.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `sleep`

Description

Sleep some seconds, no more that 30s.

Parameters

* `integer` / `s`: Seconds to sleep, no more that 30.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `timeLimit`

Description

Change the PHP execution time limit. WARNING: Handle with care, a bad use of time limit can halt the server.

Parameters

* `integer` / `s`: Seconds of new execution time limit. If is upper of 7200s, or is 0, the limit is set to 7200s.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `toJson`

Description

Translate parameters to JSON string.

Parameters

* `args` / `some`: It can receive any amount of parameters.


Responses

* `string` / `json`: The json string.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `trace`

Description

Add a new trace message

Parameters

* `string` / `command`: Executed command
* `array` / `parameters`: Array of original parameters
* `array` / `return`: Array of responses


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `usageEnd`

Description

Capture final resources consumed

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


## Package path 'bin/node_type/'

### Command `addFieldFormat`

Description

Add a new field formatter.

Parameters

* `string` / `cmd`: Command that can format the field.
* `string` / `type`: Basic type to format.
* `boolean` / `isread`: Can format field to read only.
* `boolean` / `iswrite`: Can format field to read & write.
* `boolean` / `isdefault`: This formatter is the default formatter to this type.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addNode`

Description

Add a new node.

Parameters

* `args` / `any`: A parameter for each field of the type.
* `string` / `nodetype`: Node type is from.


Responses

* `boolean` / `ok`: True/False node added
* `string` / `msg`: If error, it's a message about error
* `integer` / `nid`: ID of new node


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `addNodeField`

Description

Add a new field to a node type. It need update permission over the node type.

Parameters

* `string` / `name`: Field name
* `string` / `type`: Field type: longtext, bool, datetime, double, integer, string, password, htmltext, nodesec or other node type
* `boolean` / `iskey`: Any other record can have some value. This functionality is not using database implementation.
* `integer` / `len`: Field length if need it
* `boolean` / `required`: True/false Required field
* `boolean` / `readonly`: True/false Not writable field
* `boolean` / `locked`: True/false System field
* `boolean` / `multi`: True/false multivalue field, only applicable on relations with other node types.
* `string` / `node_type`: Node type name
* `string` / `default`: Default value
* `string` / `label`: Label to show
* `string` / `help`: Help about field


Responses

* `boolean` / `ok`: True/False field added
* `string` / `msg`: If error, it's a message about error


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addNodeType`

Description

Add a new node type, with a default string field with name 'title'.

Parameters

* `string` / `name`: Node type name
* `boolean` / `locked`: True/false System field. Optional, default false.
* `string` / `label_field`: Name of the field used how label to list nodes. Optional, default 'title'.


Responses

* `boolean` / `ok`: True/False field added
* `string` / `msg`: If error, it's a message about error
* `integer` / `nid`: ID of new node type


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `chmodNode`

Description

To change permission of node type or node that is owned by you.

Parameters

* `string` / `nodetype`: Node type that you need change permission.
* `integer` / `nid`: Node ID of the node that you need change. Optional, if it's set try change a node, else try change a node type.
* `integer` / `flags`: Integer with the new permissions.


Responses

* `boolean` / `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `chownNode`

Description

To change owner, and/or group, of the node types or nodes.

Parameters

* `string` / `nodetype`: Node type that you need change ownership or type of the node to change.
* `integer` / `nid`: Node ID of the node that you need change. Optional, if it's set try change a node, else try change a node type.
* `string` / `owner`: Mail of the user or ID of the new owner. If it's null, or it is not set, command don't change it, to set to root you must value how 0, zero.
* `string` / `group`: Title or ID of the group. If it's null, or it is not set, command don't change it, to set to root you must value how 0, zero.


Responses

* `boolean` / `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delNode`

Description

Delete a node.

Parameters

* `integer` / `nid`: Node ID to erase.
* `string` / `nodetype`: Node type is from.


Responses

* `boolean` / `ok`: True/False node erased
* `string` / `msg`: If error, it's a message about error


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delNodeField`

Description

Erase a node field. It need delete permission over the node type.

Parameters

* `string` / `nodetype`: Node type name
* `string` / `name`: Node field name to erase


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delNodeType`

Description

Erase a node type. Note: This command alter the execution time limit and reset it to the php.ini default value.

Parameters

* `string` / `name`: Node type to erase.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `formatFieldBool`

Description

Format boolean field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldDate`

Description

Format datetime field to read or write how date.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldDouble`

Description

Format decimal field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldHtmltext`

Description

Format HTML text field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldInteger`

Description

Format integer field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldLongtext`

Description

Format longtext field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldPassword`

Description

Format password field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldString`

Description

Format string field to read or write.

Parameters

* `string` / `fieldname`: Field name to the form control.
* `boolean` / `toread`: Caller need a read form.
* `boolean` / `towrite`: Caller need a write form.
* `string` / `value`: Field value.
* `integer` / `length`: Field max length.
* `boolean` / `required`: Is a required field.
* `boolean` / `readonly`: Is a read only field.
* `boolean` / `system`: Is a system field, it isn't allow write.
* `boolean` / `multivalued`: Is a multi valued field.
* `string` / `default`: Default value.
* `string` / `label`: Label.
* `string` / `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNode`

Description

Return the node content.

Parameters

* `string` / `nodetype`: Node type.
* `integer` / `node`: Node ID.


Responses

* `array` / `node`: Array with node content indexed by field name.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeHtml`

Description

Show node content in HTML.

Parameters

* `string` / `type`: Node type.
* `integer` / `node`: Node ID.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodes`

Description

Return list of nodes from a node type. All field's names must be enclosed with '`'

Parameters

* `string` / `nodetype`: Node type.
* `boolean` / `count`: Bool, If true then return number, in a 'amount' field, of nodes but without node data.
* `string` / `fields`: Comma separated string list. Optional, default '*'.
* `string` / `where`: Where condition.
* `string` / `order`: Order by fields.
* `string` / `group`: Group by fields.
* `integer` / `offset`: Index of first node to return. Optional, default 0.
* `integer` / `length`: Number of nodes to return from the offset. Optional, default 100.


Responses

* `array` / `rs`: Node array with the ID how index. Multivalued fields will be returned how related ID's array.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeDef`

Description

Get array definition of node type.

Parameters

* `string` / `nodetype`: Node type name


Responses

* `integer` / `id`: Node type ID
* `string` / `name`: Node type name
* `boolean` / `locked`: True/false, is a system node type?
* `string` / `label_field`: Name of field used how label to lists.
* `array` / `fields`: Array with field's definitions. Each field is a array with this elements: 'name', 'type', 'iskey', 'len', 'required', 'readonly', 'locked', 'default', 'label', 'help', 'multi'.
* `datetime` / `created`: Creation date.
* `integer` / `creator_node_user`: Creator ID.
* `datetime` / `modified`: Modification date.
* `integer` / `modifier_node_user`: Modifier ID.
* `integer` / `user_owner`: ID of owner user.
* `integer` / `group_owner`: ID of owner group.
* `integer` / `access`: Access flags. (nodesec)


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeDefHtml`

Description

Display definition of node type.

Parameters

* `string` / `nodetype`: Node type name


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeId`

Description

Search ID of node type by name

Parameters

* `string` / `name`: Node type name to search.


Responses

* `integer` / `id`: ID of the node type. False if not found.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeList`

Description

Return a list of node types.

Responses

* `array` / `types`: Array with node type names.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `isBasicNodeFieldType`

Description

Identify a field's node type how basic type or it's a reference to another node type.

Parameters

* `string` / `type`: The type name to test.


Responses

* `boolean` / `basic`: True/False is a basic type


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `updateNode`

Description

Update a node

Parameters

* `string` / `nodetype`: Node type of node to update.
* `integer` / `nid`: ID of node.
* `args` / `any`: A parameter for each field of the type.


Responses

* `boolean` / `ok`: True/False node updated
* `string` / `msg`: If error, it's a message about error


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


## Package path 'bin/router/'

### Command `addUrl`

Description

Add a new URL to the rewrite list.

Parameters

* `string` / `url`: The new URL, relative at root. Ex. home to http://127.0.0.1/home
* `string` / `cmd`: POST's encoded string with command and parameters. Ex. command=pageToHTML&page=home


Responses

* `boolean` / `ok`: TRUE if new URL added.
* `string` / `msg`: If FALSE contain the error message.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delUrl`

Description

Del URL to the rewrite list.

Parameters

* `string` / `url`: The URL to erase, relative at root. Ex. home to http://127.0.0.1/home


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `getRWUrls`

Description

Return a complete list of URL rewrites.

Responses

* `array` / `list`: List of URLs


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `isUrl`

Description

Query the rewrite list and return if the url is rewrited.

Parameters

* `string` / `url`: The URL to test.


Responses

* `boolean` / `ok`: TRUE if the URL exist.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


## Package path 'bin/user/'

### Command `addUser`

Description

Add a new user. All parameters are requires.

Parameters

* `string` / `mail`: The user mail.
* `string` / `pass`: The password in plain text.
* `string` / `name`: User name or nick, used how default group name too.
* `string` / `title`: User complete name.


Responses

* `boolean` / `ok`: TRUE if the user is added.
* `string` / `msg`: If ok is FALSE contains the error message.
* `integer` / `nid`: If ok is TRUE contains the new user ID.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delUser`

Description

Delete a user by ID or mail.

Parameters

* `integer` / `uid`: The user id.
* `string` / `mail`: The user mail.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `endSession`

Description

Close the user session.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getSession`

Description

Return user session data. Warning! It can display sensible data.

Responses

* `array` / `data`: Session array


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `setMyLang`

Description

Set the session language.

Parameters

* `string` / `lang`: The language code, if is '' then set the client default languages.


Responses

* `boolean` / `ok`: TRUE if ok.
* `array` / `lang`: The session language set.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `startSession`

Description

Start the user session.

Parameters

* `string` / `user`: User email to login.
* `string` / `pass`: User password to login.


Responses

* `boolean` / `ok`: TRUE if session started.
* `string` / `id`: Session ID to use how auth_token.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `sudo`

Description

Change active user without logout and login. This is the unique method to get root access, super administration. A user can do sudo when it have sudoers group.

Parameters

* `string` / `user`: User email to supplant. Root is 'root@localhost'. If this parameter is empty then we exit sudo.


Responses

* `boolean` / `ok`: TRUE if session started.


Permissions

* `Owner`: root
* `Group`: sudoers
* `Flags`: Owner: Group:Execute All:


## Package path 'bin/html/'

### Command `addBlockToPage`

Description

Add a block to a page.

Parameters

* `string` / `page`: Name ID of page.
* `integer` / `idcol`: Column ID where put the block.
* `string` / `command`: Command to execute.
* `string` / `parameters`: Parameters of command, it must be a URL encoded string.
* `integer` / `priority`: Order of blocks. Default 0, first.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addPage`

Description

Add a new page.

Parameters

* `string` / `name`: ID of page.
* `string` / `template`: Optional, path to the XML template file.
* `string` / `title`: Page title.
* `string` / `description`: Page description.
* `string` / `keys`: Page meta key words.
* `string` / `url`: Optional page URL.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `commandHelp`

Description

Display commands help.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `commandHelpWikiExport`

Description

Export commands help to a GitHub Wiki file.

Parameters

* `string` / `path`: File path where export.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delPage`

Description

Del a page.

Parameters

* `string` / `name`: ID of page.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `echoHTML`

Description

Eval, echo, a HTML+PHP code

Parameters

* `string` / `html`: String to evaluate.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `execForm`

Description

Show a form to execute a command.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `executeCommandOnline`

Description

Show a form to define the command to execute.

Parameters

* `string` / `post`: Post's parameters encoded as string.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getBaseJS`

Description

Echo base javascript assets with a content-type header of application/javascript.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `iconsList`

Description

Display reference icon's list.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `manHelpOnline`

Description

Show a form to get help about a command.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `manHTML`

Description

Echo help about a command how HTML. Ex. manHTML ('cmd' => 'manHTML'), echo this help.

Parameters

* `string` / `cmd`: The command to query.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `menuInlineToHTML`

Description

Transform a menu to HTML inline navigation bar

Parameters

* `string` / `menu`: Menu to convert.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `pageToHTML`

Description

Transform a page to HTML

Parameters

* `string` / `page`: Page to convert, see 'url_rewrite' table.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `phpInfo`

Description

Display phpInfo() response.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `rewriteBasicList`

Description

Echo a list of URLs in the system.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `templateEditor`

Description

Show template grid editor.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `templateEditorList`

Description

Echo a json list of templates. ['default', ...]}

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `templateEditorSave`

Description

Save a user template from the template editor.

Parameters

* `string` / `tpl`: Base 64 encoded HTML definition of the template.
* `string` / `name`: Template name, It must be a compatible file name.
* `string` / `title`: Template default title.
* `string` / `head`: Base 64 encoded meta information to add to the HTML head area.


Responses

* `boolean` / `ok`: TRUE if is ok.
* `string` / `msg`: In case of error the error message.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `templateToArray`

Description

Transform a XML template to HTML, it not build blocks.

Parameters

* `string` / `template`: XML to convert


Responses

* `string` / `name`: Template name.
* `string` / `title`: Default page title.
* `string` / `head`: Head content
* `string` / `body`: Body structure in HTML, it's parsed to template editor.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `textUrlEncoder`

Description

Encode/Decode a string as a URL.<p>The URL Decoder/Encoder is licensed under a Creative Commons Attribution-ShareAlike 2.0 License, http://creativecommons.org/licenses/by-sa/2.0/, by Eric Meyer, http://meyerweb.com/eric/tools/dencoder/.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `traceToHTML`

Description

Print trace information in HTML format

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `usageToHTML`

Description

Print resource consume in HTML format

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


## Package path 'bin/cfg/'

### Command `cfgAddComment`

Description

Add a comment to configuration.

Parameters

* `string` / `section`: Section.
* `string` / `comment`: Configuration comment.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgAddPath`

Description

Add a new command path.

Parameters

* `string` / `path`: New path to add.


Responses

* `Path`: Value of commands path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgAddSection`

Description

Add a new section to configuration.

Parameters

* `string` / `section`: Section name, it must be "[name]".


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgDelComment`

Description

Del a comment to configuration.

Parameters

* `string` / `section`: Section.
* `string` / `comment`: Configuration comment to delete.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgDelKey`

Description

Del a key/value of configuration.

Parameters

* `string` / `section`: Section.
* `string` / `key`: Configuration key to delete.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgDelPath`

Description

Delete a commands path.

Parameters

* `string` / `path`: Path to erase.


Responses

* `Path`: Value of commands path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgDelSection`

Description

Del a section of configuration, and all her content.

Parameters

* `string` / `section`: Section.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgGetConfigPath`

Description

Return configuration file path.

Responses

* `string` / `path`: Configuration file path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgGetKeys`

Description

Return a list of keys in a section in configuration.

Parameters

* `string` / `section`: Section to list.


Responses

* `array` / `keys`: Array of section names.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgGetPath`

Description

Return commands path.

Responses

* `Path`: Value of commands path.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgGetSections`

Description

Return a list of sections in configuration.

Responses

* `string` / `sections`: Array of section names.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgGetValue`

Description

Return value of a configuration.

Parameters

* `string` / `section`: Section to list.
* `string` / `key`: Key to read.


Responses

* `string` / `value`: Value of configuration.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `cfgSetValue`

Description

Set, or add, a value of configuration.

Parameters

* `string` / `section`: Section to list.
* `string` / `key`: Configuration key.
* `string` / `value`: Value to write.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


## Package path 'bin/gettext/'

### Command `gettextCoreExtract`

Description

Scan Pharinix to find text in gettext functions: __(), __e(), n__(), n__e(), p__(), p__e(). This explore all PHP and JS files.

Parameters

* `string` / `language`: Language code of the file.
* `string` / `reportMsgidBugsTo`: Contact information to report translation bugs.
* `string` / `lastTranslator`: Last translator name and mail.
* `string` / `languageTeam`: Language team.


Responses

* `array` / `info`: Information about each folder scan.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextExtract`

Description

Scan a folder to find text in gettext functions: __(), __e(), n__(), n__e(), p__(), p__e(). This explore all PHP and JS files.

Parameters

* `string` / `path`: Root file path to scan, relative to Pharinix root folder.
* `string` / `language`: Language code of the file.
* `string` / `projectIdVersion`: Translated software version.
* `string` / `reportMsgidBugsTo`: Contact information to report translation bugs.
* `string` / `lastTranslator`: Last translator name and mail.
* `string` / `languageTeam`: Language team.
* `string` / `po`: PO file where write results.


Responses

* `string` / `previous`: Number of items before scan.
* `string` / `items`: Number of items after scan.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextGetCoreTranslation`

Description

Return all Pharinix translation items.

Parameters

* `string` / `language`: Language code.


Responses

* `string` / `items`: List of items translated.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextGetTranslation`

Description

Return all translation items.

Parameters

* `string` / `po`: PO file to read.


Responses

* `string` / `items`: List of items translated.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextModExtract`

Description

Scan a module to find text in gettext functions: __(), __e(), n__(), n__e(), p__(), p__e(). This explore all PHP and JS files.

Parameters

* `string` / `slugname`: Module slug name.
* `string` / `language`: Language code of the file.
* `string` / `reportMsgidBugsTo`: Contact information to report translation bugs.
* `string` / `lastTranslator`: Last translator name and mail.
* `string` / `languageTeam`: Language team.


Responses

* `array` / `info`: Information about each folder scan.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextModNodeTypeExtract`

Description

Scan the module's node types to find text in labels and help literals. This use the meta.json file to select node types to explore.

Parameters

* `string` / `slugname`: Module to explore.
* `string` / `language`: Language code of the file.
* `string` / `reportMsgidBugsTo`: Contact information to report translation bugs.
* `string` / `lastTranslator`: Last translator name and mail.
* `string` / `languageTeam`: Language team.


Responses

* `string` / `previous`: Number of items before scan.
* `string` / `items`: Number of items after scan.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextNodeTypeExtract`

Description

Scan a node type to find text in labels and help literals.

Parameters

* `string` / `nodetype`: Node type to explore.
* `string` / `language`: Language code of the file.
* `string` / `projectIdVersion`: Translated software version.
* `string` / `reportMsgidBugsTo`: Contact information to report translation bugs.
* `string` / `lastTranslator`: Last translator name and mail.
* `string` / `languageTeam`: Language team.
* `string` / `po`: PO file where write results.


Responses

* `string` / `previous`: Number of items before scan.
* `string` / `items`: Number of items after scan.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `gettextSetCoreTranslation`

Description

Save a translation and compile in a MO file.

Parameters

* `string` / `language`: Language code.
* `string` / `original`: Orinignal, english, text.
* `string` / `translation`: Tranlated text.


Responses

* `boolean` / `ok`: TRUE if ok.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:




Exported 116 commands by `commandHelpWikiExport` at 2015-08-22 01:51:52