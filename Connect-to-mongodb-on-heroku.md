I have added an add on in Heroku (mLab mongodb). Then I created a collection called 'test' and inside simple elements :
 
```
[{"_id":"5ce5815efb6fc01bf23a75e7","username":"toto"},{"_id":"5ce70d8ffb6fc01bf23b5bc1","username":"titi"}]
```

Then in index.js (the express server) I connected to it and put the json in the app.get method
```
var MongoClient = require('mongodb').MongoClient;
let collection = []
var url = properties.get('mongo.url');
//Here I use a properties.ini file to hide my password mlab mongodb

MongoClient.connect(url, function(err, db) {
    console.log("Connected correctly to server");
    if (err){console.log(err);}
    collection = db.collection('test');
})
app.get('/api/users', (req, res) => {
  collection.find().toArray(function(err, docs) {
    res.json(docs)
  })
});
```

I can fetch data from the front end :
```
  state = {users : []}

  componentDidMount() {
    this.getUsers();
  }

  getUsers = () => {
    fetch('/api/users')
      .then(res => res.json())
      .then(users => this.setState({ users }))
  }
```

and access it like this in my render: 
```
{this.state.users.map((item) =>
 <li id={item._id}>
   {item.username}
 </li>
)}
```


