# Command's list

## Package path 'bin/'

### Command `addBooting`

Description

Add a command, with parameters, to the boot process. This will executed with each user petition.

Parameters

* `command`: Command to execute
* `parameters`: Post string to put in the command.
* `priority`: Priority of execution.


Responses

* `uid`: Unique ID to we can delete the boot command.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addUrl`

Description

Add a new URL to the rewrite list.

Parameters

* `url`: The new URL, relative at root. Ex. home to http://127.0.0.1/home
* `cmd`: POST's encoded string with command and parameters. Ex. command=pageToHTML&page=home


Responses

* `ok`: TRUE if new URL added.
* `msg`: If FALSE contain the error message.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `batch`

Description

Execute a serial of commands. The output of a command will be the input parameters of the next command. Always call to captureEndAll at the end.

Parameters

* `starter`: Array of parameters to merge at the start.
* `commands`: Array of commands and default parameters. This parameters, if any, will be merged with de output of previous command, with priority to this, and passed how combined parameters. Ex, [['nothing' => 'ignoredparam1=A&ignoredparam2=B'], ['nothing' => 'ignoredparam1=A&ignoredparam2=B'], ...]. If you pass how command '#clean' then batch clear the merged output.
* `echoed`: If is empty or not define the output will out in response, else will be passed how parameters to the command in this parameter. Ex: 'echoed' => 'echoJson' will echo to the browser a json representation of the response.


Responses

* `any`: The final response of the batch.
* `ok`: If error is set to FALSE, else will be unset.
* `msg`: If error is set to the error message, else will be unset. 
* `error`: If error is set to a string with the command and her input parameters, else will be unset.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `captureEnd`

Description

If any, capture the actual echo buffer and return.

Responses

* `buffer`: The string captured.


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

* `cmd`: Command that you need change permission.
* `flags`: Integer with the new permissions.


Responses

* `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `chown`

Description

To change owner, and/or group, of the command.

Parameters

* `cmd`: Command that you need change ownership.
* `owner`: Mail of the user or ID of the new owner. If it's null, or it is not set, command don't change it, to set  to root you must value how 0, zero.
* `group`: Title or ID of the group. If it's null, or it is not set, command don't change it, to set  to root you must value how 0, zero.


Responses

* `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delBooting`

Description

Delete a command from boot process.

Parameters

* `uid`: Reference ID of the boot command,


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delUrl`

Description

Del URL to the rewrite list.

Parameters

* `url`: The URL to erase, relative at root. Ex. home to http://127.0.0.1/home


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `echoJson`

Description

Echo to browser the JSON representation of parameters, try to change the HTTP header to Content-type: application/json.

Parameters

* `some`: It can receive any amount of parameters.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `echoText`

Description

Echo to browser the print_r() representation of parameters, try to change the HTTP header to Content-type: text/plain.

Parameters

* `some`: It can receive any amount of parameters.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getBlocksFromTemplate`

Description

Parse a page template and return her blocks places.

Parameters

* `page`: XML page to parse


Responses

* `blocks`: Array of blocks places.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getCommandHelp`

Description

Command's help as array.

Responses

* `help`: Help grouped by bin path. array('bin/html' => array...)


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getCommandList`

Description

Command's list as array filter by startby parameter.

Parameters

* `startby`: Filter by start of command name.


Responses

* `commands`: Result list


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getRWUrls`

Description

Return a complete list of URL rewrites.

Responses

* `list`: List of URLs


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getVersion`

Description

Return Pharinix version.

Responses

* `version`: Pharinix version.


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


### Command `isUrl`

Description

Query the rewrite list and return if the url is rewrited.

Parameters

* `url`: The URL to test.


Responses

* `ok`: TRUE if the URL exist.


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


### Command `man`

Description

Get help about a command how array. Ex. man ('cmd' => 'man'). Get this help.

Parameters

* `cmd`: The command to query.


Responses

* `help`: The help array.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `newID`

Description

Return a new unique ID as string.

Responses

* `id`: The new unique ID string.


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


### Command `registerDebug`

Description

Return the content of the commandDriver register.

Responses

* `val`: The commandDriver register array.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `sleep`

Description

Sleep some seconds, no more that 30s.

Parameters

* `s`: Seconds to sleep, no more that 30.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `timeLimit`

Description

Change the PHP execution time limit. WARNING: Handle with care, a bad use of time limit can halt the server.

Parameters

* `s`: Seconds of new execution time limit. If is upper of 7200s, or is 0, the limit is set to 7200s.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `toJson`

Description

Translate parameters to JSON string.

Parameters

* `some`: It can receive any amount of parameters.


Responses

* `json`: The json string.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `trace`

Description

Add a new trace message

Parameters

* `command`: Executed command
* `parameters`: Array of original parameters
* `return`: Array of responses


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


## Package path 'bin/html/'

### Command `addBlockToPage`

Description

Add a block to a page.

Parameters

* `page`: Name ID of page.
* `idcol`: Column ID where put the block.
* `command`: Command to execute.
* `parameters`: Parameters of command, it must be a URL encoded string.
* `priority`: Order of blocks. Default 0, first.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addPage`

Description

Add a new page.

Parameters

* `name`: ID of page.
* `template`: Optional, path to the XML template file.
* `title`: Page title.
* `description`: Page description.
* `keys`: Page meta key words.
* `url`: Optional page URL.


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

* `path`: File path where export.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delPage`

Description

Del a page.

Parameters

* `name`: ID of page.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `echoHTML`

Description

Eval, echo, a HTML+PHP code

Parameters

* `html`: String to evaluate.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `executeCommandOnline`

Description

Show a form to define the command to execute.

Parameters

* `post`: Post's parameters encoded as string.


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

* `cmd`: The command to query.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `menuInlineToHTML`

Description

Transform a menu to HTML inline navigation bar

Parameters

* `menu`: Menu to convert.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `pageToHTML`

Description

Transform a page to HTML

Parameters

* `page`: Page to convert, see 'url_rewrite' in table.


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

* `tpl`: Base 64 encoded HTML definition of the template.
* `name`: Template name, It must be a compatible file name.
* `title`: Template default title.
* `head`: Base 64 encoded meta information to add to the HTML head area.


Responses

* `ok`: TRUE if is ok.
* `msg`: In case of error the error message.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `templateToArray`

Description

Transform a XML template to HTML, it not build blocks.

Parameters

* `template`: XML to convert


Responses

* `name`: Template name.
* `title`: Default page title.
* `head`: Head content
* `body`: Body structure in HTML, it's parsed to template editor.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `textUrlEncoder`

Description

Encode/Decode a string as a URL.<p>The URL Decoder/Encoder is licensed under a Creative Commons <a href="http://creativecommons.org/licenses/by-sa/2.0/" rel="license">Attribution-ShareAlike 2.0</a> License by <a href="http://meyerweb.com/eric/tools/dencoder/" target="_blank">Eric Meyer</a>.
</p>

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


## Package path 'usr/bootstrap-form-builder/bin/'

### Command `blockFB`

Description

Echo a form builder block.

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `blockLogin`

Description

Show a example login form

Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


## Package path 'bin/node_type/'

### Command `addFieldFormat`

Description

Add a new field formatter.

Parameters

* `cmd`: Command that can format the field.
* `type`: Basic type to format.
* `isread`: Can format field to read only.
* `iswrite`: Can format field to read & write.
* `isdefault`: This formatter is the default formatter to this type.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addNode`

Description

Add a new node.

Parameters

* `any`: A parameter for each field of the type.
* `nodetype`: Node type is from.


Responses

* `ok`: True/False node added
* `msg`: If error, it's a message about error
* `nid`: ID of new node


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `addNodeField`

Description

Add a new field to a node type. It need update permission over the node type.

Parameters

* `name`: Field name
* `type`: Field type: longtext, bool, datetime, double, integer, string, password, htmltext, nodesec or other node type
* `iskey`: Any other record can have some value. This functionality is not using database implementation.
* `len`: Field length if need it
* `required`: True/false Required field
* `readonly`: True/false Not writable field
* `locked`: True/false System field
* `multi`: True/false multivalue field, only applicable on relations with other node types.
* `node_type`: Node type name
* `default`: Default value
* `label`: Label to show
* `help`: Help about field


Responses

* `ok`: True/False field added
* `msg`: If error, it's a message about error


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `addNodeType`

Description

Add a new node type, with a default string field with name 'title'.

Parameters

* `name`: Node type name
* `locked`: True/false System field. Optional, default false.
* `label_field`: Name of the field used how label to list nodes. Optional, default 'title'.


Responses

* `ok`: True/False field added
* `msg`: If error, it's a message about error
* `nid`: ID of new node type


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `chmodNode`

Description

To change permission of node type or node that is owned by you.

Parameters

* `nodetype`: Node type that you need change permission.
* `nid`: Node ID of the node that you need change. Optional, if it's set try change a node, else try change a node type.
* `flags`: Integer with the new permissions.


Responses

* `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `chownNode`

Description

To change owner, and/or group, of the node types or nodes.

Parameters

* `nodetype`: Node type that you need change ownership or type of the node to change.
* `nid`: Node ID of the node that you need change. Optional, if it's set try change a node, else try change a node type.
* `owner`: Mail of the user or ID of the new owner. If it's null, or it is not set, command don't change it, to set to root you must value how 0, zero.
* `group`: Title or ID of the group. If it's null, or it is not set, command don't change it, to set to root you must value how 0, zero.


Responses

* `ok`: TRUE if changed.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delNode`

Description

Delete a node.

Parameters

* `nid`: Node ID to erase.
* `nodetype`: Node type is from.


Responses

* `ok`: True/False node erased
* `msg`: If error, it's a message about error


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `delNodeField`

Description

Erase a node field. It need delete permission over the node type.

Parameters

* `nodetype`: Node type name
* `name`: Node field name to erase


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delNodeType`

Description

Erase a node type. Note: This command alter the execution time limit and reset it to the php.ini default value.

Parameters

* `name`: Node type to erase.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `formatFieldBool`

Description

Format boolean field to read or write.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldDate`

Description

Format datetime field to read or write how date.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldDouble`

Description

Format decimal field to read or write.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldInteger`

Description

Format integer field to read or write.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldLongtext`

Description

Format longtext field to read or write.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldPassword`

Description

Format password field to read or write.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `formatFieldString`

Description

Format string field to read or write.

Parameters

* `fieldname`: Field name to the form control.
* `toread`: Caller need a read form.
* `towrite`: Caller need a write form.
* `value`: Field value.
* `length`: Field max length.
* `required`: Is a required field.
* `readonly`: Is a read only field.
* `system`: Is a system field, it isn't allow write.
* `multivalued`: Is a multi valued field.
* `default`: Default value.
* `label`: Label.
* `help`: Help to write forms.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNode`

Description

Return the node content.

Parameters

* `nodetype`: Node type.
* `node`: Node ID.


Responses

* `node`: Array with node content indexed by field name.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeHtml`

Description

Show node content in HTML.

Parameters

* `type`: Node type.
* `node`: Node ID.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodes`

Description

Return list of nodes from a node type. All field's names must be enclosed with '`'

Parameters

* `nodetype`: Node type.
* `count`: Bool, If true then return number, in a 'amount' field, of nodes but without node data.
* `fields`: Comma separated string list. Optional, default '*'.
* `where`: Where condition.
* `order`: Order by fields.
* `group`: Group by fields.
* `offset`: Index of first node to return. Optional, default 0.
* `length`: Number of nodes to return from the offset. Optional, default 100.


Responses

* `rs`: Node array with the ID how index. Multivalued fields will be returned how related ID's array.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeDef`

Description

Get array definition of node type.

Parameters

* `nodetype`: Node type name


Responses

* `id`: Node type ID
* `name`: Node type name
* `locked`: True/false, is a system node type?
* `label_field`: Name of field used how label to lists.
* `fields`: Array with field's definitions. Each field is a array with this elements: 'name', 'type', 'iskey', 'len', 'required', 'readonly', 'locked', 'default', 'label', 'help', 'multi'.
* `created`: Creation date.
* `creator_node_user`: Creator ID.
* `modified`: Modification date.
* `modifier_node_user`: Modifier ID.
* `user_owner`: ID of owner user.
* `group_owner`: ID of owner group.
* `access`: Access flags. (nodesec)


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeDefHtml`

Description

Display definition of node type.

Parameters

* `nodetype`: Node type name


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeId`

Description

Search ID of node type by name

Parameters

* `name`: Node type name to search.


Responses

* `id`: ID of the node type. False if not found.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `getNodeTypeList`

Description

Return a list of node types.

Responses

* `types`: Array with node type names.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `isBasicNodeFieldType`

Description

Identify a field's node type how basic type or it's a reference to another node type.

Parameters

* `type`: The type name to test.


Responses

* `basic`: True/False is a basic type


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `updateNode`

Description

Update a node

Parameters

* `nodetype`: Node type of node to update.
* `nid`: ID of node.
* `any`: A parameter for each field of the type.


Responses

* `ok`: True/False node updated
* `msg`: If error, it's a message about error


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


## Package path 'bin/user/'

### Command `addUser`

Description

Add a new user. All parameters are requires.

Parameters

* `mail`: The user mail.
* `pass`: The password in plain text.
* `name`: User name or nick, used how default group name too.
* `title`: User complete name.


Responses

* `ok`: TRUE if the user is added.
* `msg`: If ok is FALSE contains the error message.
* `nid`: If ok is TRUE contains the new user ID.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner:Read,Write,Execute Group:Read, All:


### Command `delUser`

Description

Delete a user by ID or mail.

Parameters

* `uid`: The user id.
* `mail`: The user mail.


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

* `data`: Session array


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `startSession`

Description

Start the user session.

Parameters

* `user`: User email to login.
* `pass`: User password to login.


Responses

* `ok`: TRUE if session started.
* `id`: Session ID to use how auth_token.


Permissions

* `Owner`: root
* `Group`: root
* `Flags`: Owner: Group: All:Execute


### Command `sudo`

Description

Change active user without logout and login. This is the unique method to get root access, super administration. A user can do sudo when it have sudoers group.

Parameters

* `user`: User email to supplant. Root is 'root@localhost'. If this parameter is empty then we exit sudo.


Responses

* `ok`: TRUE if session started.


Permissions

* `Owner`: root
* `Group`: sudoers
* `Flags`: Owner: Group:Execute All:




Exported 83 commands by `commandHelpWikiExport` at 2015-04-25 01:11:01