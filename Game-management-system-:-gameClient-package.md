## Game management system
 
**AutomaticPlay class 1-3:**                                                                                   
Explanation: Runs the game on the server and updates the graphical interface, each class by number of bots.  
Central functions:
public  void test1(WindowMange window)-Initializes the server and graphical interface to the desired graph and runs the game. 
public  static void thread(game_service game)-During the whole game move the robots move forward.    
 **AlgoGameRooboteStart class:** 
Explanation: An algorithm that selects where to put the robots at the beginning of the game based on the value of the highest fruit.   
public AlgoGameRooboteStart(game_service game,int numGame)-A constructor that initializes the test of where to place the robots at the beginning of the game. 
public void getEdgeMaxValueFruit1-3() - Sets each robot a different starting point based on the fruit value.  
**AlgoGameWhereTheRoobotsGo class**:
Explanation: An algorithm that selects a different target for each robot in the game according to the distance.
   AlgoGameWhereTheRoobotsGo (game_service game,ArrayList<Integer>src, int game_num) - A builder that gets the game and stages from each robot what fruits are closest to it and sends algorithms to test the best target for robots. 
**WindowMange class**:
Explanation: Responsible for realizing the game for a comfortable visual interface and  changes taking place in the game.  
**KML_game class:** 
Explanation: Exports the graph and bots in the game to a kml file and allows them to be displayed at execution time.        
**Fruit class:** A class that builds a fruit variable that contains all the data on the fruit.       
**GameResultsInformation  class:** 
Explanation: Gets information about the games and the results and arranges the,  information that can be displayed in a user-friendly way. I have built two functions that conveniently arrange useful information.           
**MainPlayAutomatic class:** 
Explanation: Launches the game and sends it to the appropriate class if it is a stage if 1 2 or 3 robots


