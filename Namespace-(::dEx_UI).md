## Details in namespace \(`::dEx_UI`\)
User Interface of "dExtractor.tcl".
### Variables
- `$idx`: array index

### Commands
- `@help`  
  It shows help.  

- `@exit`  
  It ends this program.  

- `@src filePath`  
  It loads additional Tcl script.  
  - `$filePath`: file path of Tcl script to load  

- `@reset`  
  It resets internal parameters.  

- `@title TITLE`  
  It sets data title.  
  - `$TITLE`: new title name  

- `@read ?filePath? ?char? ?numerical? ?encoding?`  
  It reads a file as sample and updates sample counted data.  
  If all arguments are omitted then it only updates counted data.  
  - `$filePath`: file path to read
  - `$char`: split characters; standard white-space is default setting
  - `$numerical`: boolean (`0|1`) indicates if it regards data as numerical data; `0` is default value
  - `$encoding`: encoding name  

- `@graph ?dx? ?min? ?char?`  
  It makes a graph as ASCII art.  
  A block is a unit for dealing with data frequency  
  - `$dx`: a number \(`!\$dx<1`\) that represents a value which is equivalent to a block in a graph; `1` is default value
  - `$min`: the least value \(`!\$min<0`\) to show in a graph; `0` is default value
  - `$char`: a character that is used as a block in a graph; "\#" is default value  

- `@title TITLE`  
  it sets data title.  
  - `$TITLE`: new title name  

- `@output_help`  
  it shows a help of output.