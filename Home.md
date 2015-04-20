#ScreenCapture
> Oh boy!


## Compatability 
Java 1.7 and 1.8. 
We could support java 1.6 but you should rather upgrade your Java. :toilet: 


## Usage
### Running
Run the file as an executable jar as you prefer. 
Double click on it, or from the command line: <code>java -jar ScreenCapture.jar</code>  
### Using
* Mark out an area with your mouse, and hit <code>Enter</code> on your keyboard. 
* If you want to redraw the rectangle, just drag out a new one.
* To exit, hit <code>Escape</code> on your keyboard.


## Plugins
ScreenCapture has support for plugins, which can do several useful actions to your captured image. You specify which plugins to load in ScreenCapture's configuration file. The default location for the configuration file is `~/.ScreenCapture/config.txt`, but you may specify another path using the `-c` or `--config` flag. If the file doesn't exist, the program will create a default configurationfile. The configuration file should be YAML-formatted. Please note that JSON is valid YAML, and may be used in your config file. <bold>YAML doesn't support indenting by tabs. You must use spaces for indenting!</bold>

_Example configuration file:_
<blockquote>
[
    {
        "path": "~/.ScreenCapture/plugins/Uploader.jar",
        "configuration": {
            "directory" : "/web/img/",
            "server" : "login.server.com",
            "port" : "22",
            "user" : "myusername",
            "privateKey" : "C:\\.ssh\\id_rsa",
            "httpServer" : "http://server.com/img/"
        },
    {
        "path": "~/.ScreenCapture/plugins/FileSaver.jar",
        "configuration": {}
    }
]
</blockquote>

Each plugin-entry must specify the _path_ and _configuration_ for your plugin. The _path_ is simply where the plugin-jar is located, this should be either a URL-formatted string or a string containing the filesystem-path. Tildes in your path will be expanded to your user's homedirectory. The _configuration_ variable holds configuration values used by the plugin. Most often, each plugin will have special requirements for what this variable should hold.

## Downloads
For using ScreenCapture, you only need _ScreenCapture.jar_.
If you want to develop plugins, you can download the _Plugin.jar_ and its source.