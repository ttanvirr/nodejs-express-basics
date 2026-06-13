## Initial Setups

### Initialize npm with package.json file

- If there is not node modules installed already (and no package.json file)

```bash
npm init -y
```

- Change the script 'start' following way:

package.json->

```json
"scripts": {
    "start": "node app.js"
  },
```

- now node server can be run by 'npm start' and node will run the file 'app.js'

### Install nodemone

- keeps running the server and automatically restarts the node application when file changes

```bash
npm install --save-dev nodemon
```

- Now add a script for nodemon:

package.json ->

```json
"scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
```

- now use the command 'npm run dev' to run the server

### Install express

```bash
npm install express
```

### Start express server, listen to a port, and print someting

app.js

```js
const express = require("express")
const app = express()

app.get("/", (req, res) => {
  console.log("user hit the resource")
  res.status(200).send("<h1>Home Page</h1>")
})

app.listen(5000, () => {
  console.log("Server is running on port 5000...")
})
```

### Side note:

If you want to convert your project type from 'CommonJs' to 'module',  
add 'type': 'module' in package.json

package.json

```json
"type": "module",
```

- Now you can use 'import' instead of 'require'
