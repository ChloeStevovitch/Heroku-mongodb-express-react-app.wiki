## Ce projet s'inspire du site https://daveceddia.com/deploy-react-express-app-heroku/

Fonctionne sous windows

# Créer un projet rapidement : 

```
mkdir newproject
cd newproject
npm init -y
npm add express
type nul > index.js
```

## Editer le fichier pour qu'il contienne : 
```
const express = require('express');
const path = require('path');
const app = express();
var PropertiesReader = require('properties-reader');
var properties = PropertiesReader('properties.ini');
// Serve static files from the React app
app.use(express.static(path.join(__dirname, 'client/build')));
var MongoClient = require('mongodb').MongoClient;
let collection = []
var url = properties.get('mongo.url');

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

// The "catchall" handler: for any request that doesn't
// match one above, send back React's index.html file.
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname+'/client/build/index.html'));
});

const port = process.env.PORT || 5000;
app.listen(port);

console.log(`Password generator listening on ${port}`);
```


# Créer à la racine du projet un fichier properties.ini et rajouter : 
```
mongo.url = <url de votre base de données>
```


# Editer le package du json du projet pour rajouter : 
```
"scripts": {
    "start": "node index.js",
    "heroku-postbuild": "cd client && npm install && npm run build"
  }
```

## Créer l'app react : 
`create-react-app client`

## Editer le package.json dans le dossier client pour ajouter :
`"proxy": "http://localhost:5000"`

## Editer le app.js du dossier client : 
```
import React, { Component } from 'react';
import './App.css';

class App extends Component {
  // Initialize state
  state = {users : []}

  componentDidMount() {
    this.getUsers();
  }

  getUsers = () => {
    fetch('/api/users')
      .then(res => res.json())
      .then(users => this.setState({ users }))
  }

  render() {

    return (
      <div className="App">
        {/* Render the passwords if we have them */}
        {this.state.users.length ? (
          <div>
            <h1>Users : </h1>
            <ul className="users">
              {this.state.users.map((item) =>
                <li id={item._id}>
                  {item.username}
                </li>
              )}
            </ul>
            <button
              className="more"
              onClick={this.getUsers}>
              Get Users
            </button>
          </div>
        ) : (
          // Render a helpful message otherwise
          <div>
            <h1>No users :(</h1>
            <button
              className="more"
              onClick={this.getUsers}>
              Try Again?
            </button>
          </div>
        )}
      </div>
    );
  }
}

export default App;
```

## Créer un dossier git et commiter : 
```
git init
echo node_modules > .gitignore
git add .
git commit -m "Initial commit"
```


# Deployer sur heroku

```
heroku create
git push heroku master
```
visiter l'adresse qui est donnée dans le terminal
