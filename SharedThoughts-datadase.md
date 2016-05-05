##Shared Thoughts

the database is mongodb , all the data save in object instead in tables.
you can see in server page the database : 

## insert user to db
```javascript
var insertUser= function (json) {
    mongoClient.connect("mongodb://localhost:27017/users", function (err, db) {
        if (err) {
            console.log("err");
            callback(null);
        }
        var collection = db.collection('users');
        collection.insert(json);


        db.close();
    });
}
  
```