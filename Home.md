# Welcome to the GORM Migrations wiki!

This tool is designed for [go-gorm](https://gorm.io/)

## Installation

```go
$ go get "github.com/olman99/gorm-migrations"
```
## Getting Started

`You must have a migration package in your module.`

The commands supported by this tool are the following:

- **migrations:migrate**

- **migrations:rollback**

- **migrations:rollback:last**

- **migrations:create**

  > This command needs the name of migrations as parameter
  >
  > Two flags cant be sent to it:
  >
  > _--path_: The relative path of the migrations package
  >
  > _--table_: The name of the table to be migrated

  Examples:

  ```go
  go run "path to executable" migrations:create name_of_migration --path=path_to_migration_package --table=name_of_table
  ```

