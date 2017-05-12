Debug this application with [Visual Studio Code](https://code.visualstudio.com/) is really easy. You only need to create a `.vscode/launch.json` file in the project folder.

The following file allows you to debug the application using the `docker-compose` configuration of the project. Remember to update the `IP_ADDRESS` placeholder with the IP of your docker host. If you're using a virtual machine, use its IP. If you're developing in Linux, just use `localhost`:

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "attach",
      "name": "Backend",
      "address": "IP_ADDRESS",
      "port": 5858,
      "localRoot": "${workspaceRoot}/",
      "remoteRoot": "/app/",
      "protocol": "inspector"
    },
    {
    "name": "Client",
    "type": "chrome",
    "request": "launch",
    "url": "http://IP_ADDRESS:3001",
    "webRoot": "${workspaceRoot}/src",
    "userDataDir": "${workspaceRoot}/.vscode/chrome",
    "sourceMapPathOverrides": {
      "webpack:///src/*": "${webRoot}/*"
    }
  }]
}
```