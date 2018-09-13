The following [helpers](https://github.com/rappopo/cuk/wiki/Helpers) are made available to use:

| JSON | XML | YML |
|------|-----|-----|
|[jsonRead](#helperutiljsonreadtext-opts)|[xmlRead](#helperutilxmlreadtext-opts-validate)|[ymlRead](#helperutilymlreadtext-opts-safe)|
|[jsonReadFile](#helperutiljsonreadfilefile-opts)|[xmlReadFile](#helperutilxmlreadfilefile-opts-validate)|[ymlReadFile](#helperutilymlreadfilefile-opts-safe)|
|[jsonWrite](#helperutiljsonwriteobj-opts)|[xmlWrite](#helperutilxmlwriteobj-opts-declaration)|[ymlWrite](#helperutilymlwriteobj-opts-safe)|
|[jsonWriteFile](#helperutiljsonwritefilefile-obj-opts-overwrite)|[xmlWriteFile](#helperutilxmlwritefilefile-obj-opts-declaration-overwrite)|[ymlWriteFile](#helperutilymlwritefilefile-obj-opts-safe-overwrite)|

## helper('util:jsonRead')(text[, opts])

Read and parse json string

#### Arguments

- `text`: string to parse, *required*
- `opts`: options, *optional*

#### Returns

Returns parsed javascript object or throw Error

## helper('util:jsonReadFile')(file[, opts])

Read and parse json file

#### Arguments

- `file`: absolute file path including its extension, *required*
- `opts`: options, *optional*

#### Returns

Returns parsed javascript object or throw Error

## helper('util:jsonWrite')(obj[, opts])

Serialize javascript object to its representative string

#### Arguments

- `obj`: object to serialize, *required*
- `opts`: options, *optional*

#### Returns

Returns serialized representaton or throw Error

## helper('util:jsonWriteFile')(file, obj[, opts[, overWrite]])

Serialize javascript object to its representative string and saved as json file

#### Arguments

- `file`: absolute file path including its extension, *required*
- `obj`: object to serialize, *required*
- `opts`: options, *optional*
- `overWrite`: allow overwrite existing file, *optional*, defaults to `true`

#### Returns

Returns serialized representaton or throw Error

## helper('util:xmlRead')(text[, opts[, validate]])

## helper('util:xmlReadFile')(file[, opts[, validate]])

## helper('util:xmlWrite')(obj[, opts[, declaration]])

## helper('util:xmlWriteFile')(file, obj[, opts[, declaration[, overWrite]]])

## helper('util:ymlRead')(text[, opts[, safe]])

## helper('util:ymlReadFile')(file[, opts[, safe]])

## helper('util:ymlWrite')(obj[, opts[, safe]])

## helper('util:ymlWriteFile')(file, obj[, opts[, safe[, overWrite]]])



