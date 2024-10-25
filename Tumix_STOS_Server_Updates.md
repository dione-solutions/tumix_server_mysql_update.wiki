# Introduction
On STOS, we have found some occurances of the same erros detailed for `tumix_server`.
To see the details, you can check the corresponding page (tha should be linked with each topic).
In here, we'll be focused on listing the files.

# Topics
- 1 - [Known issues](#known-issues)
- 1.1 - [mysql_stmt_execute](#mysql_stmt_execute)
- 2 - [Dependency update](#dependency-update)

## Known issues

### mysql_stmt_execute

For more reference about the error, see [mysql_stmt_execute](./Tumix_Server_Updates#mysql_stmt_execute).

#### Modified Files:
The modification was applied to the following files to ensure consistency in the use of replacements in all queries involving LIMIT and OFFSET:

- src/utils/front/pf-truck-number.util.ts
- src/utils/front/pf-transport-request.util.ts
- src/utils/front/pf-transport-received.util.ts


## Dependency update

Since STOS runs with a dependency from `tumix_server/common-develop` tags ([common-develop](./Tumix_Server_Common_Develop_Updates.md)), it's necessary to update the tags referenced on `package.json`.
Until this moment, there was a single update required, targeting the tag below:

```
STOS-20240826
```