## Ce projet s'inspire du site https://daveceddia.com/deploy-react-express-app-heroku/

Fonctionne sous windows

# Créer un projet rapidement : 

```
mkdir newproject
cd newproject
npm init -y
npm add express password-generator
type nul > index.js
```

## Editer le fichier pour qu'il contienne : 
```
const express = require('express');
const path = require('path');
const generatePassword = require('password-generator');
const app = express();
// Serve static files from the React app
app.use(express.static(path.join(__dirname, 'client/build')));
// Put all API endpoints under '/api'
app.get('/api/passwords', (req, res) => {
  const count = 5;
  // Generate some passwords
  const passwords = Array.from(Array(count).keys()).map(i =>
    generatePassword(12, false)
  )
  // Return them as json
  res.json(passwords);
  console.log('Sent ${count} passwords');
});
// The "catchall" handler: for any request that doesn't
// match one above, send back React's index.html file.
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname+'/client/build/index.html'));
});
const port = process.env.PORT || 5000;
app.listen(port);
console.log('Password generator listening on ${port}');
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
  state = { passwords: [] }
  // Fetch passwords after first mount
  componentDidMount() {
    this.getPasswords();
  }
  getPasswords = () => {
    // Get the passwords and store them in state
    fetch('/api/passwords')
      .then(res => res.json())
      .then(passwords => this.setState({ passwords }));
  }
  render() {
    const { passwords } = this.state;
    return (
      <div className="App">
        {/* Render the passwords if we have them */}
        {passwords.length ? (
          <div>
            <h1>5 Passwords.</h1>
            <ul className="passwords">
              {/*
                Generally it's bad to use "index" as a key.
                It's ok for this example because there will always
                be the same number of passwords, and they never
                change positions in the array.
              */}
              {passwords.map((password, index) =>
                <li key={index}>
                  {password}
                </li>
              )}
            </ul>
            <button
              className="more"
              onClick={this.getPasswords}>
              Get More
            </button>
          </div>
        ) : (
          // Render a helpful message otherwise
          <div>
            <h1>No passwords :(</h1>
            <button
              className="more"
              onClick={this.getPasswords}>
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
