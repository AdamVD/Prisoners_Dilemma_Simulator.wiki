<h2>General Information on the Iterated Prisoner's Dilemma</h2>

<p>
The iterative version of the prisoner's dilemma gives the "game" multiple rounds. Each new round has a certain weight, or discount parameter, that is applied to each player's scores for a given round. The formula for retrieving the value of this weight is <code>&omega;<sup>n-1</sup></code>, where <code>0&lt;&omega;&le;1</code> and <code>n</code> is the current round number.
</p>

<blockquote>
Ex: During the fifth round of a simulation between two prisoners when <code>&omega;=.75</code>, the weight is <code>.75<sup>4</sup>&asymp;.316</code>
</blockquote>

<p>
In this simulator, the number of rounds in each "game" between two prisoner algorithms is a different random number every game, with a user-defined maximum. <a href="Link to wiki page">This can be changed to a constant if desired</a>. The value for calculating weight, <code>&omega;</code>, is a user-defined constant, remaining the same throughout all "games". <a href="Link to wiki page">This can be changed to a random value if desired</a>. The winner of a given "game" would be the player with the highest number of points upon completion of the random number of rounds, however the result of individual games is not important for this simulator.
</p>

<h2>Evolution</h2>

<p>
In order to quickly determine which prisoner algorithm is the most effective when compared to others, a <em>survivial of the fittest</em> type evolution was introduced into the simulator. The steps of this evolutionary process are as follows:
<ol>
    <li>Each prisoner plays every other prisoner</li>
    <li>Prisoner's are sorted by cumulative points from all games</li>
    <li>The bottom half of the prisoners are "killed off"</li>
    <li>The remaining prisoners "reproduce"</li>
    <li>The scores for each prisoner are reset</li>
    <li>Back to step one until stopped</li>
</ol>

In its current state, the simulator is able to handle hundreds of fairly simple prisoners without taking large amounts of time.
</p>