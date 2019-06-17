const { MongoClient } = require("mongodb");
const uri = 'mongodb://localhost:27017/arulDB';  // mongodb://localhost - will fail

(async function() {
  try {

    const client = await MongoClient.connect(uri,{ useNewUrlParser: true });
    var myobj = { name: "Ajith Kumar", age: "28", address: "Delhi" }; 
    var db=client.db("arulDB");
    db.collection("test").insertOne(myobj,function(err, res) {  
        if (err) 
        console.log("err on insert in collection"+err);  
        console.log("1 record inserted");  
         
        });  
      
  } catch(e) {
    console.error(e)
  }

})()