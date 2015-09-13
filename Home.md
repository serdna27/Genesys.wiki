# Genesys Wiki => AKA Generating Systems

As developers sometimes we have a pattern of developing software, we might like to have a standard structure of our code or simple write some code based on existing projects we have. I decided to create this project first to fully understand the scala language and also for speed up my development process in my personal projects. 

With this tool you can generate code from Database,Xml Files and Json Files. The Xml option generation is still limited compared to Database and we are still working with the Json option. For the moment you can start working with database approach. Let's say you want to create a simple c# class based on a table you have in your database. First download the app and put in your path.

## Genesys Arguments
Before running the app we need to understand the options we have. Below is a screenshot:
 

## Configuration File
We can create this file using genesys app:genesys -gc
```json
{  
   "source":{  
      "database":{  
         "host":"jdbc:database://host/db",
         "user":"user",
         "pwd":"password",
         "dbType":"sql-server|postgres|mysql|oracle",
      },
      "xml":{  
         "folderContent":"folder where the xml files are located."
      },
      "json":{  
         "folderContent":"same as xml."
      }
   },
   "sourceType":"db",
   "typeMapping":{  
      "int":"int",
      "smallint":"int"
      "nvarchar":"string",
      "varchar":"string",
      "datetime":"DateTime",
      "bit":"bool",
      "text":"string",
      "serial":"int"
   },
   "useTypeMapping":true,
   "keysFormat":[  
      {  
         "name":"name",
         "format":"pascalCase"
      },
      {  
         "name":"#fields.name",
         "format":"pascalCase"
      }
   ],
   "templates":[  
     {  
         "content":"YOUR-PATH/dto.cs",
         "setting":{  
            "saveOnDisk":true,
            "suffixName":"DTO",
            "directory":"YOUR-PATH/"
         }
      }
   ]
}
```