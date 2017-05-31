The goal of this simulator is to make the creation of new strategies as easy as possible. To achieve this, new prisoner objects inherit from a superclass named <em>Prisoner</em>. The code for this superclass can be found in <a href="https://github.com/AdamVD/Prisoners_Dilemma_Simulator/blob/master/src/Strategies/Prisoner.java"><em>src/Strategies/Prisoner.java</em></a>. To create your own prisoner algorithm, make a new public class with a name of your choice, and extend the Prisoner superclass.

```
package Strategies;

public class ClassName extends Prisoner {
    ...
}
```
<h3>Required Methods</h3>
At a minimum, your class must override three methods from the superclass. They are: <em>choose</em>, <em>evolve</em>, and <em>toString</em>.

<h4>choose()</h4>
The choose method will be called when the prisoner is asked to make a decision, exploit or comply. It is up to your algorithm to do any necessary processing to determine its decision. The boolean values for the two options are defined by constant fields in the <em>Prisoner</em> superclass. I would strongly recommend using <code>return EXPLOIT;</code> or <code>return COMPLY;</code> to avoid confusion.
<br><br>
From the <em>AlwaysComply</em> strategy:

```
public class AlwaysComply extends Prisoner {
    @Override
    public boolean choose() {
        return COMPLY;
    }
}
```

<h4>evolve()</h4>
The evolve method will be called when the prisoner survives a generation, and is now being asked to reproduce/evolve. This expects a single new prisoner to be returned that will be added to the pool of prisoners for the next generation. In its simplest form, this method will return a new object that is an exact copy of the prisoner the method was called on. <em>This requirement will be removed in version 1.2 for prisoner objects that do not require custom constructors.</em>
<br><br>
From the <em>AlwaysComply</em> strategy:

```
public class AlwaysComply extends Prisoner {
    @Override
    public Prisoner evolve() {
        return new AlwaysComply();
    }
}
```

Optionally, if you would like your algorithm to introduce actual evolution, you might choose to initialize your new object using randomly generated parameters that will change the behavior of your prisoner.

<h4>toString()</h4>
This method simply tells the interface what information to show about your prisoner object. For readability and functionality, it should be short and show the cumulative score of the prisoner.
<br><br>
From the <em>AlwaysComply</em> strategy:

```
public class AlwaysComply extends Prisoner {
    @Override
    public String toString() {
        return "Always Comply with cumulative score: " + cumulativeScore;
    }
}
```

<h3>Optional Methods</h3>
You may choose to implement any of these methods depending on the level of customization you have implemented in your prisoner strategy. Along with these methods that can be overridden from the superclass, you can create any number of your own methods and fields to run your decision making algorithm and store information.

<h4>notifyOpponentChoice(boolean choice)</h4>
This method notifies the prisoner of what the other prisoner's choice was in the previous round. This method is called upon the completion of each round.
<br><br>
From the <em>TitForTat</em> strategy:

```
public class TitForTat extends Prisoner {
    private boolean prevOppMove = COMPLY;
    @override
    public void notifyOpponentChoice(boolean choice) {
        prevOppMove = choice;
    }
}
```

<h4>notifyGameOver()</h4>
This notification method is called on both relevant prisoner objects at the end of a game. It can be used to reset certain fields contained within your object, or any other purpose you see fit. <strong>The function must include a line to reset the score of the prisoner:</strong> <code>score = 0;</code>. <em>This requirement will be removed in version 1.01 to prevent errors.</em>
<br><br>
From the <em>TitForTat</em> strategy:

```
public class TitForTat extends Prisoner {
    private boolean prevOppMove = COMPLY;
    @Override
    public void notifyGameOver() {
        score = 0;
        prevOppMove = COMPLY;
    }
}
```

<h4>notifyGenerationOver()</h4>
This notification method is called on all living prisoner's at the end of a generation (after all games are played). It can be used to reset certain fields contained within your object, or any other purpose you see fit. <strong>The function must include a line to reset the cumulative score of the prisoner:</strong> <code>cumulativeScore = 0;</code>. <em>This requirement will be removed in version 1.01 to prevent errors.</em>