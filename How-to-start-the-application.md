# How to start the application (in development)

Here is the process to work on the Bastet project. 

First, open **Visual Studio Code** and open the project folders : **bastet-ui** and **bastet-server**.
You can create a workspace if you want, it is recommended to do so to avoid redoing this step everytime you want to work on bastet.
Then, open a terminal and split it in : there is a simple button for that. I let you find it ! 😉

## Start the UI

In the first terminal, we can start the angular application. We kept the basic command **ng serve**.
It will start a local server on port 4200. That is the URL to test Bastet : **http://localhost:4200**
A browser sync will also be launched so that you don't have to refresh your browser after each modification.
```
cd bastet-ui
ng serve
```

## Start the server

In the second terminal, we will launch the server with the "npm run dev" command.
It will start a "restart on save" process. It is the server side equivalent of Angular's the browser sync.
Each time you CTRL+S, it will restart the server for you ! 🙏

```
cd bastet-server
npm run dev
```

Now then, once you've done all this, the application is up and running on **http://localhost:4200**, go check it ! 
If you have problem, you can ask [LudovicYOL](https://github.com/LudovicYOL) for help ! 🐼