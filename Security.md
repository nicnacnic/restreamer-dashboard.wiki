## Contents

## Introduction To Security
With the dashboard, you have access to various controls built-in to Node-Red to secure your controls. 

## Password Protection
You're able to set up a password to control who has access to both the editor and the dashboard. This is stored in your local configuration file, ```settings.js```.

### Editor Password
To change the editor password, look for ```adminAuth: {``` in your configuration file. You'll want to uncomment the line, then change the username, password, and permissions. The editor supports multiple users with multiple permissions. The default user is named ```admin``` and the password is ```password```, but it's highly recommended to generate your own password, go to the [Generating Passwords](#generating-passwords) section of this page to learn more.

- ```username```: A username for the editor. Default: admin
- ```password```: A password for the editor. It is stored in hash using the bcrypt algorithm. Default: $2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.
- ```permissions```: The permissions for that user. A star (```*```) provides full administrator permissions, and ```read``` provides access but no editing permissions. Default: *

```bash
adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.",
            permissions: "*"
        }]
    },
```
To add another user, just add another entry in the ```users: [{``` array with a username, password, and permissions.
```bash
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.",
            permissions: "*"
        },
        {
            username: "user",
            password: "$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.",
            permissions: "read"
        }]
    },
```
### Dashboard Password
To change the dashboard password, look for ```httpNodeAuth: {``` in your configuration file. You'll want to uncomment the line, then change the username, password. Unlike the editor, the dashboard only supports one user. The default user is named ```user``` and the password is ```password```, but it's highly recommended to generate your own password, go to the [Generating Passwords](#generating-passwords) section of this page to learn more. A dashboard user won't be able to log in and view the editor, unless they also have the username and password for the editor.
- ```user```: A username for the dashboard. Default: admin
- ```pass```: A password for the dashboard. It is stored in hash using the bcrypt algorithm. Default: $2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN.

```bash
httpNodeAuth: {user:"user",pass:"$2a$08$zZWtXTja0fB1pzD4sHCMyOCMYz2Z6dNbM6tl8sJogENOMcxWV9DN."},
```

### Generating Passwords
## Using HTTPS
