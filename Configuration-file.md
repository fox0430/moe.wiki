Write moe's configuration file in toml.  
The location is
```
~/.config/moe/moerc.toml
```
You can use the example > https://github.com/fox0430/moe/blob/master/example/moerc.toml

# Setting items
## Standard table
Display line numbers (bool)  
default is true
```
number
```
Display status bar (bool)  
default is true  
```
statusBar
```
Enable syntax highlighting (bool)  
default is true  
```
syntax
```
Set tab width (Integer)  
default is 2  
```
tabStop
```
Automatic closing brackets (bool)  
default is true  
```
autoCloseParen
```
Automatic indentation (bool)  
default is true  
```
autoIndent
```
Set cursor shape of the terminal emulator you are using (String)
```"block"``` or ```"ibeam"```  
default is block
```
defaultCursor
```
Set cursor shape in normal mode (String)
```"block"``` or ```"ibeam"```  
default is block
```
normalModeCursor
```
Set cursor shape in insert mode (String)
```"block"``` or ```"ibeam"```  
default is ibeam
```
insertModeCursor
```

## StatusBar table
Display current mode (true)  
```
mode
```

