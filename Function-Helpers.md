The following function helpers are available to use:

- [jsonRead](#jsonreadtext-opts)
- [jsonReadFile](#jsonreadfilefile-opts)
- [jsonWrite](#jsonwriteobj-opts)
- [jsonWriteFile](#jsonwritefilefile-obj-opts-overwrite)
- [xmlRead](#xmlreadtext-opts-validate)
- [xmlReadFile](#xmlreadfilefile-opts-validate)
- [xmlWrite](#xmlwriteobj-opts-declaration)
- [xmlWriteFile](#xmlwritefilefile-obj-opts-declaration-overwrite)
- [ymlRead](#ymlreadtext-opts-safe)
- [ymlReadFile](#ymlreadfilefile-opts-safe)
- [ymlWrite](#ymlwriteobj-opts-safe)
- [ymlWriteFile](#ymlwritefilefile-obj-opts-safe-overwrite)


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



