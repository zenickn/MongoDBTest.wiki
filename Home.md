# GetStarted
First you have to install mongoDB from here:
https://www.mongodb.com/try/download/community

Download the community server
once done just go in and click connect , a database will be created for you.

# Code
Model - contain entity models, all the getter and setter
Program - main 
MongoCRUDManager - program(main) will call this class to do CRUD stuffs.
```
//----------init the database and set up connections
    private IMongoDatabase db;
    public MongoCRUDManager(string database) {
            //change your server url here
            String connectionString = "mongodb://localhost:27017"; // your mongod server
            //var client = new MongoClient(); // default any running
            var client = new MongoClient(connectionString);
            //create connection to database
            db = client.GetDatabase(database);

    }
```

### Create data
//-----------insert record
//table is the table name , record is the data that you want to insert
//T type means - A generic type parameter allows you to specify an arbitrary type T to a method at compile-time, without specifying a concrete type in the method or class declaration.

    public void InsertRecord<T>(string table, T record)`
        {
            var collection = db.GetCollection<T>(table);`
            collection.InsertOne(record);`
        }
### Read data
    public List<T> LoadRecord<T>(string table)
        {
            var collection = db.GetCollection<T>(table);

            //SELECT * from table
            //get all the row
            return collection.Find(new BsonDocument()).ToList();//find return a fluent
        }

### Read specific data by ID
    //Guid is the ID that mongodb creates which is unique
    public T LoadRecordById<T>(string table, Guid id) {
            var collection = db.GetCollection<T>(table);

            //where clause, condition statement
            //Eq means Equals ==, got others also
            var filter = Builders<T>.Filter.Eq("Id",id);

            //return 1 only cause its by ID
            return collection.Find(filter).First();
            //if return by condition
            //return collection.Find(filter).ToList();
        }

### Create or Update
    public void UpsertRecord<T>(string table, Guid id, T record)
        {
            //insert or an update base on what is needed.
            //is like merge , if available update else create

            var collection = db.GetCollection<T>(table);

            //replace one : if find an id that match with the id we pass in in the collection
            //if yes , delete the record and put new record in the place
            //if not , insert new record.
            var result = collection.ReplaceOne(
                    new BsonDocument("_id", id),
                    record,
                    new UpdateOptions { IsUpsert = true}
                );
        }

###Delete Record
```
    public void DeleteRecord<T>(string table, Guid id)
        {
            var collection = db.GetCollection<T>(table);
            var filter = Builders<T>.Filter.Eq("Id", id);
            collection.DeleteOne(filter);
        }
```
