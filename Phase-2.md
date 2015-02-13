





Team 16
Phase 2 Design

Austin Soderquist
Anna Sokolova
Peter Anderson
Mikey Murphy
Jillian Koontz


1. Write a document explaining the following aspects of your design:
 	a. Explain in detail how you will implement the Observer pattern in your Model. 

Our ModelFacade object will inherit from Java’s Observable class, and the controllers will inherit from Java’s Observer class. The ModelFacade contains a reference to the ClientModel, so when the proxy returns new data, we will update the ModelFacade’s ClientModel reference to point to the new ClientModel, and then we will call setChanged() and notifyObservers() on the ModelFacade. The controllers will be notified of the new change and they will ask the ModelFacade for the new data. The controllers will then update the views.

b. Explain in detail how you will use the State pattern to change the behavior of your controllers based on the current game state. As a specific example, explain in detail how your MapController will apply the state pattern. What are the different states? What will the MapController’s behavior be in each state? 

We will use the State Pattern for the more complex controllers such as the MapController and DomesticTradeController. We will create an abstract State class that will contain necessary methods with a default implementation, and we will have states that inherit from this class that will override the default implementations depending on the allowable actions for each game state. Each controller will have a reference to the State object, and when the game’s state changes, the controller will update its State object to reflect the change. Though we haven’t decided the best method of doing this, we will also broadcast the change in states so that all controllers will sync their state to the current state.
Our MapController will use states to determine which view to show (normal view or edit view), which object is being moved/placed, and if an action can be performed. Following is a list of states and actions that can be performed in each state:
* Login
* * Views: This state will hide both views of the map
* * Action(s): This state will not allow any action to be completed on the map
* * Follow-up state: (Successful Login) Join Game or (Failed Login) Login
* Join Game
* Views: This state will hide both views of the map
* Action(s): This state will not allow any action to be completed on the map
* Follow-up state: (Create Game button pressed) Create Game, (Not currently user’s turn) Waiting, (Game has not yet been set up) Setup, or (current user’s turn) Roll
* Create Game
* Views: This state will hide both views of the map
* Action(s): This state will create the layout for the map
* Follow-up state: Waiting
* Waiting
* Views: This state will show the normal view of the map
* Action(s): This state will not allow any action to be completed on the map
* Follow-up state: (No player has cards, and every player has less than 2 roads and settlements each) Setup, or Roll
* Setup
* Views: This state will show the edit map view
* Action(s): This state will allow a user to place one road and one settlement for free.
* Follow-up state: Waiting
* Roll
* Views: This state will show the regular map view (as well as the rolling dialog)
* Action(s): This state will not allow user to interact with the map
* Follow-up state: (User rolled a 7 or used a Soldier card) Move Robber, (User clicks on enabled road icon) Build Road,  (User clicks on enabled settlement icon) Build Settlement, or (User clicks on enabled city icon) Build City.
* Move Robber
* Views: This state will show the edit map view
* Action(s): Player may move mouse over map hexes. When mouse enters a hex, there will be a ghost image that lets the user know whether or not a robber may be placed. User can click on allowed hexes and the game will then prompt user to select a victim. The view will then switch to the normal map view.
* Follow-up state: (Player uses a Soldier card) Move Robber, (User clicks on enabled road icon, or RoadBuilding Card is played) Build Road,  (User clicks on enabled settlement icon) Build Settlement, (User clicks on enabled city icon) Build City, or (Player finishes turn) Waiting.
* Build Road
* Views: This state will show the edit map view
* Action(s): Player may move mouse over map hexes. Map will determine nearest edge and whether a road can be placed or not. If a road can be placed, and a user clicks, a road will be built from the user’s supply of roads. The view will then switch to the normal map view.
* Follow-up state: (Player uses a Soldier card) Move Robber, (User clicks on enabled road icon, or RoadBuilding Card is played) Build Road,  (User clicks on enabled settlement icon) Build Settlement, (User clicks on enabled city icon) Build City, or (Player finishes turn) Waiting.
* Build Settlement
* Views: This state will show the edit map view
* Action(s): Player may move mouse over map hexes. Map will determine nearest vertex and whether a settlement can be placed or not. If a settlement can be placed, and a user clicks, a settlement will be built from the user’s supply of settlements. The view will then switch to the normal map view.
* Follow-up state: (Player uses a Soldier card) Move Robber, (User clicks on enabled road icon, or RoadBuilding Card is played) Build Road,  (User clicks on enabled settlement icon) Build Settlement, (User clicks on enabled city icon) Build City, or (Player finishes turn) Waiting.
* Build City
* Views: This state will show the edit map view
* Action(s): Player may move mouse over map hexes. Map will determine nearest vertex and whether a city can be placed or not. If a city can be placed, and a user clicks, a city will be built from the user’s supply of cities. The view will then switch to the normal map view.
* Follow-up state: (Player uses a Soldier card) Move Robber, (User clicks on enabled road icon, or RoadBuilding Card is played) Build Road,  (User clicks on enabled settlement icon) Build Settlement, (User clicks on enabled city icon) Build City, or (Player finishes turn) Waiting.

2. Create the following two UML sequence diagrams: 
a. Create a sequence diagram that shows in detail how the Server Poller will periodically update the client Model. Be sure to show how the GUI gets updated to reflect the new state of the Model.

The main application will instantiate a swing timer. Our poller will then be initialized and registered as an ActionListener on the swing timer. The delay between notifications will be set to ~2000 ms. When the poller is periodically notified it will run through a procedure of functions to retrieve the updated model. The procedure will go as follows. 
1) The poller will call the retrieveCurrentModel method that the server proxy provides. 
2) Once the proxy returns the updated model (or null if no updated model exists) the poller will conditionally (if a new model was retrieved) pass the model to the model facade. 
3) The model facade will then notify the controllers (as observers) that the model has been updated. 
4) Lastly, the controllers will give new data to the view, which will display the current game to the user.
https://www.lucidchart.com/invitations/accept/95606ee5-277f-47b4-80f2-99b664682d4a

b. Create a sequence diagram that shows in detail what your program will do when a player places a road. Start the diagram at the point where the user clicks to place the road, and end the diagram

Prior to the placement of the road, the calls were made to determine the validity of the edgeLocation and the playerId, as stated by the UI design. For this diagram we are assuming that the parameters are valid and the client can place a road at the specified location.
User clicks on a hex edge to place a road.
MapView calls the buildRoad method on the MapController.
Controller calls the buildRoad method on its State Object and blocks the GUI until it receives the response.
If the state is GamePlay, the controller calls the buildRoad method on the ServerProxy.
ServerProxy serializes the arguments using Serializer and sends the POST request to the server.
Within the server, the model is updated; the updated model is returned to the proxy.
The proxy deserializes the model using Serializer and passes the updated model to the Populator class.
The Populator populates the ClientModel and calls the Java Observable update() function to signal of the change in the model.
Controllers (that are Observers of the ClientModel) are notified that the ClientModel has changed and the controllers re-initialize corresponding views. MapController gets the response and unblocks the GUI.
The MapView displays with the newly placed road.
https://www.lucidchart.com/invitations/accept/eb9cca83-382b-495f-8d08-d46d206974d2


 
