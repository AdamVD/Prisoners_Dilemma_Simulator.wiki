<h2>Getting Files Set Up</h2>
After cloning the repository to your desired location, there should be little or no set up required to get the simulator up and running. The unit testing class located in <em>src/model/EvoTests.java</em> requires the JUnit JARs to run. If you do not already have this in your Java library you may choose to download them from <a href="http://junit.org/junit4/">here</a>. You may also choose to simply delete this testing class if you are only interested in running the simulator.

<h2>Running with the Text UI</h2>
Currently the only choice for running the evolutionary simulator is through a text user interface. <em>A graphical UI will be released with version 2.0.0</em>. This text UI relies on changing the simulator's parameters directly in the UI's source code. The text UI can be found in <em>src/console_UI/EvolutionTUI.java</em>. Open this file and reference the documentation accompanying each field to change the parameters of your simulation. More information is also provided below:

<h4>Adding Prisoners</h4>
You may add and remove prisoners to the simulation in the static block beneath the prisonerInitialization field. Follow the provided format for adding your own prisoners to the simulation. <strong>Your custom prisoner class must exist within the <em>Strategies</em> package. It must also contain a default constructor (no parameters). See <a href=Creating-a-Prisoner-Strategy>Creating a Prisoner Strategy</a> if your prisoner is not working properly.</strong>

```
final static HashMap<String, Integer> prisonerInitialization = new HashMap<>();
static{  // add values to the map with the format ("strategy_name", integer number of this type)
    prisonerInitialization.put("AlwaysExploit", 600);
    prisonerInitialization.put("AlwaysExploit", 500);  // only the second entry persists into the simulation
    prisonerInitialization.put("TitForTat", 950);
    prisonerInitialization.put("PermanentRetaliation", 0);  //zeroed entries are ignored
}
```

Once you change the fields contained in the class to your liking you are ready to go, run the main method and the simulation will begin! During simulation you will be prompted at the end of each generation to stop the simulator <code>Q</code>, move on to the next generation <code>N</code>, or simulate as fast as possible until you manually stop the program <code>F</code>. <strong>Keep in mind that most simulations end within only a few generations, and that the program will not automatically stop when one strategy wins (takes over the entirety of the population).</strong> <em>Version 2.0.0 will introduce automatic stopping and minimum generation time</em>.