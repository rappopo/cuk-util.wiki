The following [helpers](https://github.com/rappopo/cuk/wiki/Helpers) are made available to use:

| JSON | XML | YML |
|------|-----|-----|
|[jsonRead](#jsonreadtext-opts)|[xmlRead](#xmlreadtext-opts-validate)|[ymlRead](#ymlreadtext-opts-safe)|
|[jsonReadFile](#jsonreadfilefile-opts)|[xmlReadFile](#xmlreadfilefile-opts-validate)|[ymlReadFile](#ymlreadfilefile-opts-safe)|
|[jsonWrite](#jsonwriteobj-opts)|[xmlWrite](#xmlwriteobj-opts-declaration)|[ymlWrite](#ymlwriteobj-opts-safe)|
|[jsonWriteFile](#jsonwritefilefile-obj-opts-overwrite)|[xmlWriteFile](#xmlwritefilefile-obj-opts-declaration-overwrite)|[ymlWriteFile](#ymlwritefilefile-obj-opts-safe-overwrite)|

## jsonRead(text[, opts])

Read and parse json string

#### Arguments

- `text`: string to parse, *required*
- `opts`: options, *optional*

#### Returns

Returns parsed javascript object or throw Error

## jsonReadFile(file[, opts])

Read and parse json file

#### Arguments

- `file`: absolute file path including its extension, *required*
- `opts`: options, *optional*

#### Returns

Returns parsed javascript object or throw Error

## jsonWrite(obj[, opts])

Serialize javascript object to its representative string

#### Arguments

- `obj`: object to serialize, *required*
- `opts`: options, *optional*

#### Returns

Returns serialized representaton or throw Error

## jsonWriteFile(file, obj[, opts[, overWrite]])

Serialize javascript object to its representative string and saved as json file

#### Arguments

- `file`: absolute file path including its extension, *required*
- `obj`: object to serialize, *required*
- `opts`: options, *optional*
- `overWrite`: allow overwrite existing file, *optional*, defaults to `true`

#### Returns

Returns serialized representaton or throw Error

## xmlRead(text[, opts[, validate]])

## xmlReadFile(file[, opts[, validate]])

## xmlWrite(obj[, opts[, declaration]])

## xmlWriteFile(file, obj[, opts[, declaration[, overWrite]]])

## ymlRead(text[, opts[, safe]])

## ymlReadFile(file[, opts[, safe]])

## ymlWrite(obj[, opts[, safe]])

## ymlWriteFile(file, obj[, opts[, safe[, overWrite]]])



