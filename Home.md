Welcome to the clipper wiki!

## Specification Schema

### Clipper object

| Field Name | Type |
|------------|------|
| name       |string|
| version    |string|
| usage      |string|
| action|string|
|flags|[Flag Object]|
|commands|[Command Object]|


### Flag object

| Field Name | Type |
|------------|------|
| name       |string|
| value      |string|
| type       |string|
| usage      |string|
| aliases    |[string]|
| envVars    |[string]|

### Command object

| Field Name | Type |
|------------|------|
| name       |string|
| usage      |string|
| action     |string|
| flags      |[Flag Object]|
| subCommands|[Command Object]|

