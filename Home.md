# Ycm
The base class to convert between ConfigObjects and files
The methods in this class are not static because
there might be additional settings for a Ycm in the future
Use YcmDefault for default settings of Ycm and static access of this default Ycm

# Annotations for fields in a Config Object
## YcmField
tags a field in a ConfigObject for when it is converted to a file

## YcmInlineComment
comments a path in a Yaml file
This is the inline version that will write the comment
on the same line, the path is specified on

## YcmNewlineComment
comments a path in a Yaml file
This is the newline version which will write the comment
on the line before the line that the path is specified on
