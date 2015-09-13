# Genesys Wiki => AKA Generating Systems

As developers sometimes we have a pattern of developing software, we might like to have a standard structure of our code or simple write some code based on existing projects we have. I decided to create this project first to fully understand the scala language and also for speed up my development process in my personal projects. 

With this tool you can generate code from Database,Xml Files and Json Files. The Xml option generation is still limited compared to Database and we are still working with the Json option. For the moment you can start working with database approach. Let's say you want to create a simple c# class based on a table you have in your database. First download the app and put in your path.

## Genesys Arguments
Before running the app we need to understand the options we have.
```code
     -e, --entities
       Entities to process separated by comma.
       Default: []
    -f, --file
       Json Configuration File.
       Default: configuration.json
    -gc, --gconfig
       Generate Configuration Files and folders.
       Default: false
    -h, --help
       Show help.
       Default: false
    -st, --stemplates
       Show the templates included in the config file.
       Default: false
    -tf, --templates-files
       Templates files to process, if not templates files are specified all
       templates files will be generated.
       Default: []
    -v, --version
       Show Version
       Default: false
```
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
### Configuration Options
1. **source**: In this section we specify the source we are going to use. For this section we have the following settings:
    * Database:Database Setting.
    * Xml:Xml folder files.
    * Json:Json folder files.
2. **sourceType**: We specify the source type we are going to be using. This can be Database,Xml or Json.
3. **typeMapping**: In this section we create a map between the type of our language and the type of the database. For example if you need to convert varchar to string.
4. **useTypeMapping**: Specify if we are going to be using the typeMapping, if we don't specified this the type will the same as the database column.
4. **keysFormat**: There are couple context variables some of those are name and fields.name. In this section we specify the format of those variable during the generation process, it could be pascalCase or camelCase.
5. **templates**: This is an array of the templates we are going to be using for code generation.Below the options for the template section:
    * Content: File containing our template.
    * setting: Section where we specify the settings for the template.
        * saveOnDisk: Indicate if we are going to save the result on disk.
        * suffixName: The suffix used for the file being generated. For example we have an table called           house and we specify a suffix equals to DTO the resulting file name will be HouseDTO.
        * preffixName: The same as suffix but the change will appear at the beginning of the file, for example DTOHouse.
        * directory:   The directory where we want to save the file being generated.

