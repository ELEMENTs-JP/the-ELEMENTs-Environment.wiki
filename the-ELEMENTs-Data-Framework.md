The framework additionally contains an integrated data framework with which database applications can be developed in a fast way.

![ELEMENTS GO Data Framework](https://raw.githubusercontent.com/ELEMENTs-JP/the-ELEMENTs-Environment/master/ELEMENTs.Environment/Screenshots/ELEMENTS_GO.png)

[ELEMENTs GO Data Framework on nuget](https://www.nuget.org/packages/ELEMENTS.GO.SQLite/)

> Nuget Command: ```Install-Package ELEMENTS.GO.SQLite```

## How does the database framework work?
The ELEMENTs GO database framework is based on the .NET Core Entity Framework version 5, implementing a factory and a set of factory methods. In this sample implementation SQLite was used because SQLite does not require a separate database server and therefore the implementation can be illustrated very easily. 

## How to create a database
To be able to create a database with the current implementation you only have to consider the following points:

1.) Define a master GUID
This GUID is used to assign all records to a so-called principal, a master, i.e. a global owner. Each record is marked with this GUID. 
```
Guid masterGUID = new Guid("D6E81B59-9228-497E-A286-5633AAFC1F15");
```

2.) Instantiate the factory with the IFactory interface
Since this is a factory approach, you should instantiate the SQLiteFactory with the IFactory interface.
```
IFactory factory = new SQLiteFactory();
```
From now on, you basically have access to the entire database functionality. Of course, in the next steps you still need to use the master GUID and specify an optional location for the database file.

3.) Set the database path
SQLite is a file-based database. For this you have to set the database path. If you do not set a database path, the database will be stored relatively in the application directory. 
```
factory.SetDatabasePath();
```

With the method: 'SetDatabasePath()' you combine the relative file path with the file name and provide an absolute path storage.

```
public void SetDatabasePath()
{
    SQLiteContext.FullFilePath = SQLiteContext.FullDirectory + SQLiteContext.DbFileName;
}
```
You can also set the individual paths manually in the context class beforehand.

4.) Create the database
With the method: 'factory.CreateDatabase()' you will create the database.
```
IFactoryStatus status = factory.CreateDatabase();
```

## Database Manager
To manage or use the database functionalities you can use the ISQLiteService interface, which you have to integrate in the "StartUp.cs" as a central service. The control "DatabaseManager" shows you how to implement the interface.

> ELEMENTS.Controls.Database.DatabaseManager.razor

![Database_Management](https://raw.githubusercontent.com/ELEMENTs-JP/the-ELEMENTs-Environment/master/ELEMENTs.Environment/Screenshots/DatabaseMngt.png)

### Startup.cs Implementation
In the following code example you can see how to implement the interface as a central service in the Startup.cs file.
```
public void ConfigureServices(IServiceCollection services)
{
     services.AddSingleton<ISQLiteService, SQLiteService>();
}
```

## How to add an item to the database
To add a dataset to the ELEMENTs GO framework, you should use a repository. If you have set the database path and created the database before, e.g. in Startup.cs or via a configuration routine, then you can easily create a record with the following code.

```
Guid itemGUID = Guid.NewGuid();
IInputDTO input = InputDTO.CreateTemplate(itemGUID, Value, MasterGUID, AppType, ItemType);
IDTO dto = factory.Create(input);
```
The Guid is used as a unique identifier. The MasterGUID identifies the principal. The 'Value' property is the string you want to insert into the database. The 'AppType' defines a string that tells which application it is. It is a so called application identifier. The 'ItemType' says what kind of record it is. ItemTypes can be e.g. 'Customer', 'Product', etc.

![Add_Item_Image](https://raw.githubusercontent.com/ELEMENTs-JP/the-ELEMENTs-Environment/master/ELEMENTs.Environment/Screenshots/AddItem.png)

The AddItem Control implements uses the AddItemRepository via the interface IAddItemRepository. This makes the implementation transparent and allows you to do different implementations.

> ELEMENTS.Controls.Collection.AddItemrazor