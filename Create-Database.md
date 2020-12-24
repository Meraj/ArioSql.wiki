for creating a database simply use CreateDatabase Class in your MainActivity

```kotlin
val database = CreateDatabase(applicationContext)
database.version(1) // set Database Version for updating database in future
database.database("myNewDatabase") // Database Name
database.table("table_one") // new Table 
database.column("id","INTEGER PRIMARY KEY AUTOINCREMENT") // table_one column
database.column("contact_number","BIGINT (256)") // table_one column
database.column("contact_name","VARCHAR (255)") // table_one column
database.init() // initialize Database
```

Example :
```kotlin
        val database = CreateDatabase(applicationContext)
        database
                .version(1) // Database Version (For Upgrading Database in future)
                .database("myNewDatabase") // Database Name
                .table("table_one") // New Table
                   .column("id","INTEGER PRIMARY KEY AUTOINCREMENT") // table_one column
                   .column("contact_number","BIGINT (256)") // table_one column
                   .column("contact_name","VARCHAR (255)") // table_one column
                .table("table_two") // New Table
                    .column("id","INTEGER PRIMARY KEY AUTOINCREMENT") // table_two column
                    .column("text_message","VARCHAR (255)") // table_two column
                .init() // initialize Database
```

