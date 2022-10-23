# Tutorial
## Table of Contents
[Downloading the App](https://github.com/COS301-SE-2022/Board-Game-Companion-App/wiki/Tutorial/_edit#downloading-the-app)

[Game Collections](https://github.com/COS301-SE-2022/Board-Game-Companion-App/wiki/Tutorial/_edit#game-collections)

[Using a Script](https://github.com/COS301-SE-2022/Board-Game-Companion-App/wiki/Tutorial/_edit#using-a-script)

[Viewing the Details of a Game Session](https://github.com/COS301-SE-2022/Board-Game-Companion-App/wiki/Tutorial/_edit#viewing-the-details-of-a-game-session)

[Creating and Publishing a Script](https://github.com/COS301-SE-2022/Board-Game-Companion-App/wiki/Tutorial/_edit#creating-and-publishing-a-script)

[Creating and Using a Neural Network Model](https://github.com/COS301-SE-2022/Board-Game-Companion-App/wiki/Tutorial/_edit#creating-and-using-a-neural-network-model)

## Downloading the app
The Board Game Companion App qualifies as a progressive web app (PWA) and can be downloaded on desktop and mobile devices.
### Desktop
After navigating to the application in a browser of your choice, the highlighted icon should be visible to the right of the URL.
Clicking it will provide a prompt to install the application.

![image](https://user-images.githubusercontent.com/100769371/197405042-cfa4ca0d-74df-44fd-84a6-032caa9ca713.png)

### Mobile
After navigating to the application in your mobile device's browser, the highlighted icon should be visible to the right of the URL.
Taping it will provide a prompt to install the application.

![Samsung Internet](https://user-images.githubusercontent.com/100769371/197405111-361b2112-03f8-40bd-aeb3-79a2a6308d1e.jpg)

## Game Collections
The Board Game Companion App allows its users to create manage and view their board game collections within the application.

### Creating a Collection
Collections can be viewed on the 'Collections' page.
Favourites is the default collection and exists for all users.
Clicking on the plus will prompt the user to name the new Collection.

![image](https://user-images.githubusercontent.com/100769371/197405547-fce5c7df-0d81-414d-bce1-fa36b720267c.png)

The user can then save the new collection.
The collection is saved locally, the user will need to login with google if they wish to save collections across different devices.

![image](https://user-images.githubusercontent.com/100769371/197405628-5961b629-2da5-427a-a2b9-20085a64bdd4.png)


### Adding a Game to a Collection

The user can navigate to the 'Games' page to view the games listed on the application.
They can search for a specific game or view the recommended games.

![image](https://user-images.githubusercontent.com/100769371/197405852-15b3b01e-7ad5-472a-bb84-5367b7d6f04b.png)


Upon clicking on a game they will be taken to the 'game details' page.
The user can click on the plus icon to add the board game to the collection of their choice.

![image](https://user-images.githubusercontent.com/100769371/197405885-2eb5f860-06e4-41d8-b187-35edc892fe3d.png)


### Editing a Collection

On the 'Collections' page a user can select a specific collection to view its contents.
The collection can be deleted using the cross icon next to its name.

![image](https://user-images.githubusercontent.com/100769371/197406009-4d79a8b4-2848-48e9-8387-bf096d907eec.png)

A board game can be removed by hovering over it (clicking on it on mobile) and clicking the trash icon.

![image](https://user-images.githubusercontent.com/100769371/197406158-126fbd3b-d0ce-46ed-9725-03954151d23f.png)

## Using a Script

The available scripts for a board game in you collection will be displayed to the user in the 'Collections' page.
Clicking on a specific board game will display its scripts.

![image](https://user-images.githubusercontent.com/100769371/197406879-44722a7c-f046-46a4-a0e2-b14e9b3db8aa.png)

The scripts will also be displayed on the 'details' page for a specific board game.

![image](https://user-images.githubusercontent.com/100769371/197406937-1b2f8a17-792b-49db-a881-bb7731753b5e.png)

Clicking on the script will display the 'script details' page.
You can download the script here.

![image](https://user-images.githubusercontent.com/100769371/197406990-d7f88ad0-2f1a-43df-b17f-e9fd971119ac.png)

On the 'scripts' page you can click on the downloads tab to view all the scripts you have downloaded.
Clicking on the play button for a script will send you to the script executor.

![image](https://user-images.githubusercontent.com/100769371/197407112-86560b8c-02ba-4d57-880f-2706a6b65e1b.png)

The script executor contains the interface for interacting with the script.
Prompts and messages will be displayed in the text area below the input bar.
The input bar is used to send text input back to the script.
The history tab can be used to view all the prior interactions should a user get lost

## Viewing the Details of a Game Session

The 'Sessions' page shows the records of all games played using a script in the app.

![image](https://user-images.githubusercontent.com/100769371/197407967-60d9b239-d851-4811-83b7-a561de2ebcaf.png)

The user can on the information icon to view the full details of the game that was played.

![image](https://user-images.githubusercontent.com/100769371/197408004-d5cddc3c-74a8-466b-8ede-e6db08e437e9.png)

## Creating and Publishing a Script

A user must be signed in to create and publish scripts on the application.
The user can go to the 'script' page and view the my scripts tab.
The user can click on the kebab menu and select 'new' to create their own script.
The user must supply an image, name, board game and description for the new script.
They can then hover over the script and click the edit icon to enter the editor.

![image](https://user-images.githubusercontent.com/100769371/197408198-9700fc66-664f-4323-83be-442afd65f7b5.png)

The editor acts as the in app development environment for the script.
Help documentation is available in the toolbar, and should be useful in helping the user create a syntactically correct script. 
The sidebar allows the user to navigate through the components of the scripts code.
A status bar in the bottom left provides feedback on the save status of the script and can be clicked on for error reports.
The visual version of the DSL can be accessed by clicking view and visual.

![image](https://user-images.githubusercontent.com/100769371/197408439-2e087329-1561-4530-88c7-e23f5bd21b8f.png)

The script requires a State, at least one player, and an endgame (telling the script when it should end) in order to run.

![image](https://user-images.githubusercontent.com/100769371/197408523-2402475e-0891-46ec-844a-8ed3110d56cd.png)

Navigating back to the 'Scripts' page under the 'My Scripts' tab.
We can again click on the on the kebab menu and select list view.
We can then click on a particular script to edit its details including clicking on the rocket to publish the script.

![image](https://user-images.githubusercontent.com/100769371/197416647-6ebbd1b8-6087-4ad6-a7c0-4e3ffb685751.png)


## Creating and Using a Neural Network Model

The user can create a neural network within the application by navigating to the 'models' page and clicking on the 'train' tab.
A CSV file is required where each line contains a comma separated list of inputs and expected outputs.
The indexes of these values must be specified to the system.
The data must then be normalised by specifying the min/max values for each input.
After clicking analyse, the system will tell you how many valid and invalid data entries were detected.

![image](https://user-images.githubusercontent.com/100769371/197409212-0a7d665a-1109-4392-8db6-49c45f1f3d78.png)

The user can then click on the 'architecture' tab.
Here the user can select the layout of the neural network.
Research may be needed to decide on which activation will work best for the provided data set.

![image](https://user-images.githubusercontent.com/100769371/197409347-9fcf1fbb-c5f8-46f0-b876-64b97d726f54.png)

The user can then click on the 'configure' tab.
Here the user can select the optimization function used to train the network.
The user also needs to provide a name for the network in order to save it.

![image](https://user-images.githubusercontent.com/100769371/197409381-f9fe97e2-2053-4505-9054-9ffd2613afb4.png)

The general tab will list all trained models as well as provide feedback on training results.

![image](https://user-images.githubusercontent.com/100769371/197412842-f7237bf2-c376-475b-a607-e968712bf6cc.png)

Upon entering the Editor for a script, we can click on 'models' and 'update' in the toolbar in order to use to add the model to the given script.
Further information about the models is available under the help tab.

![image](https://user-images.githubusercontent.com/100769371/197415345-5f3addee-5953-4be2-bf61-3c7545a6a120.png)

