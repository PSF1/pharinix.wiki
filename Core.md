Pharinix execute index.php on each user call, see .htaccess.

It don't consider HTML how the default output format, although if don't have other it output HTML, param `interface=1`. Commands must output her results as array and if it's necessary translate to JSON, XML, HTML, or other, with help of commands like echoJson, param `interface=echoJson`.

A jQuery call to load a json result should be:

`$.ajax({

    type: "POST",

    url:  "<?php echo CMS_DEFAULT_URL_BASE; ?>",

    data: {

        command: "templateEditorList",

        interface: echoJson, // Interface = echoJson to see result how json encoded string.

        }

}).done(function ( data ) {

    // Do something...

});`

This call can get something like:

`{

"0":"etc\/templates\/pages\/default.xml",

"1":"etc\/templates\/pages\/two_column.xml",

"2":"etc\/templates\/pages\/two_column_right.xml"

}`

And this is the implementation of the command templateEditorList:

` 
if (!class_exists("commandTemplateEditorList")) {

    class commandTemplateEditorList extends driverCommand {

        public static function runMe(&$params, $debug = true) {

            // Get the list of templates

            $data = driverTools::lsDir("etc/templates/pages/", "*.xml");

            // output, to the client, how json
            
            //TODO: Update command and example in documentation.

            driverCommand::run("echoJson", $data["files"]);

        }

        public static function getHelp() {

            return array(

                "description" => "Echo a json list of templates. ['default', ...]}", 

                "parameters" => array(), 

                "response" => array()

            );

        }

    }

}

return new commandTemplateEditorList();
` 

So easy, no? :D

The related call only need execute index.php, a few of structural loads, and the command itself.

### Hooks

All commands have two hooks, before and after the execution. For example, to `nothing` command we have `beforenothingHook` and `afternothingHook`.

Hooks list:

driverCommandGetAlertHook
