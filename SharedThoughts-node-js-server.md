##node js server

##open shift server host - http://sharedthoughts-sharedthoughts.rhcloud.com
register:

```JavaScript
router.post('/register',jsonParser,function (req,res) {
   mongoClient.connect("mongodb://localhost:27017/users",function (err,db) {
       if(err){
           res.status(400);
           res.end("error  connect mongodb");
       }
       try{
           var collection =db.collection('users');  // collection
           var json=JSON.parse(JSON.stringify(req.body));


           var getUser=function (data) {
               if(data==null){
                   res.status(200);
                   console.log(" genaral error");
               }
//if user not exist , insert the user to database and register
               else if(data.response=="userNotFound"){
                   insertUser(json);
                   var userResponse=JSON.parse("{\"response\":\"ok\"}");
                   res.json(userResponse);
                   res.end();
               }

//if user exist do not allow to register again
               else{
                   var userResponse=JSON.parse("{\"response\":\"exist\"}");
                   res.json(userResponse);
                   res.end();
               }
           }
           userExiest(getUser,json);


       }catch (ex){
           res.status(400);
           res.json(null);
           res.end();
       }
       db.close();
   }) 
});


var userExiest= function (callback,json) {
    mongoClient.connect("mongodb://localhost:27017/users", function (err, db) {
        if (err) {
            callback(null);
        }
        var collection = db.collection('users');
        collection.find($and{"email": json.email},{"password": json.password}).toArray(function (err, items) {
            try {
                if (err) {
                    console.log("error serch user");
                    callback(null);
                }
                else if (items.length) {
                    var userId = JSON.stringify(items[0]);
                    var data = JSON.parse(userId);
                    callback(data);
                }
                else {
                    var str="{\"response\":\"userNotFound\"}";
                    var userResponse=JSON.parse(str);
                    callback(userResponse);
                }
            } catch (ex) {
                callback(null);
            }
            db.close();

        });
    });
}



var insertUser= function (json) {
    mongoClient.connect("mongodb://localhost:27017/users", function (err, db) {
        if (err) {
            callback(null);
        }
        var collection = db.collection('users');
        collection.insert(json);


        db.close();
    });
}

```