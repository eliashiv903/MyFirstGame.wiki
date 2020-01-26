## Game management system
 
**AutomaticPlay class 1-3:** Runs the game on the server and updates the graphical interface, each class by number of bots.  
**AlgoGameRooboteStart class:** An algorithm that selects where to put the robots at the beginning of the game based on the value of the highest fruit.      
**AlgoGameWhereTheRoobotsGo class**:An algorithm that selects a different target for each robot in the game according to the distance.     
**WindowMange class**:Responsible for realizing the game for a comfortable visual interface and  changes taking place in the game.  
**KML_game class:** Exports the graph and bots in the game to a kml file and allows them to be displayed at execution time.        
**Fruit class:** A class that builds a fruit variable that contains all the data on the fruit.       
**GameResultsInformation  class:** Gets information about the games and the results and arranges the, 
  information that can be displayed in a user-friendly way.
  I have built two functions that conveniently arrange useful information.           
**MainPlayAutomatic class:** Launches the game and sends it to the
  appropriate class if it is a stage if 1 2 or 3 robots


