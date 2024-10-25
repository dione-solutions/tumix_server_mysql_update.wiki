# Introduction
On STOS, we have found some occurances of the same erros detailed for `tumix_server`.
To see the details, you can check the corresponding page (tha should be linked with each topic).
In here, we'll be focused on listing the files.

# Topics
- 1 - [Known issues](#known-issues)
- 1.2 - [mysql_stmt_execute](#mysql_stmt_execute)

## Known issues

### mysql_stmt_execute

for mor reference about the error, see [mysql_stmt_execute](wiki/Tumix_Server_Updates.md#mysql_stmt_execute).


#### Modified Files:
The modification was applied to the following files to ensure consistency in the use of replacements in all queries involving LIMIT and OFFSET:

- src/utils/front/pf-truck-number.util.ts
- src/utils/front/pf-transport-request.util.ts
- src/utils/front/pf-transport-received.util.ts