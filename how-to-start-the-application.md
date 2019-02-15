# How to start the application (in development)

Here is the process to work on the Bastet project. 

First, open **Visual Studio Code** and open the project folders : **bastet-ui** and **bastet-server**
You can create a workspace if you want, to avoid doing this step each time you want to work on bastet.
Then, open a terminal and split it in : there is a simple button for that. I let you find it ! 😉

## Start the UI

In the first terminal, we can start the angular application. We kept the basic command **ng serve**.
It will start a local server on port 4200. That the URL to test Bastet : **http://localhost:4200**
A browser sync will also be launched so that you don't have to refresh your browser at each modification.
```
cd bastet-ui
ng serve
```

## Start the server

In the second terminal, we will launch the server with the "npm run dev" command.
It will start a "restart on save" process. It works like the browser sync of Angular, but server side.
Each time you CTRL+S, it will restart the server for you ! 🙏

```
cd bastet-server
npm run dev
```

Now, the application is working on **http://localhost:4200** ! 
If you have problem, you can ask LudovicYOL for help ! 🐼