# Tank AI Assignment
This was a group  project that produced at my time at univeristy that covered various different methods when it comes to designing AI methods and pathfinding algorithms for simulation and games and secured a 93% for the entire group. 
This projects was produced in Unity using C#.


Project outline:
We were tasked with building multiple different AI systems that would control a tank who's capabilities were predefined within a base abstract class of which we would need to inherit from 
and build our AI systems.These AI systems indcluded and were not limited to, finite state machines, rule based systems, and more advanced methods such as behaviour trees along with 
combinations of these systems for higher marks. The moudle also had a heavy focus on code reusability and flexbility so the systems we designed had a large focus on abstraction and the use of base classes 
for example all of the states for the state machine system had a base state class that inlcudeed methods like start, update and exit all of which were abstract methods allowing us to build our own states through 
inherting from the base state class while being able to easily plug them into the main state machine system due to all the states deriving from one main abstract state class.  

We also had a list of particualr behaviours that we would need to implement within these systems from behaviours like retreat, chase, attack, and search all of which had to be included within the 
systems we designed along with needing to define our own behaviours to push our systems further, requiring us to carefully consider the scenario that we were applying our AI systems to ensuring that 
our desgin for the behaviours aligned with what was needed and that they performed well as we were also judged based on how functional the behaviours for all of the AI systems we implmented were along with
how they performed.

The AI systems we implmented as a group: 

Finite state machine - this particualr system had an overarching state machine class that would be responsible for updating the current state and swaping between states, in this case all states 
contained singular behaviours with each state being a particualr class that would inherit from the base abstarct class for states allowing them to be easily inserted into the main state machine to be 
updated. This system also included unique behaviours aside from the ones outlined, those being wait,ambush,and dodge adding greater complexity and more expansion to the state machine beyond what was given. 
This AI system became the foundation for our other more complicated systems.

<img width="1452" height="743" alt="image" src="https://github.com/user-attachments/assets/208b80fb-70af-4830-918e-3510913922cc" />


Finite state machine + rule based system - this particualr system took a more global approach to state switching with there being particualr global rules defined that would control when states would 
switch rather than the states having to define when they needed to switch, these rules consisted of various booleans known as stats that that represented the current condtion of the tank. All of these rules 
and booleans were define in a singualr place allowing for much better control over when the states would switch and made it easier to add conditions for state switching as all it required as an addtion of new stats 
that goverened a particualr rule. Each rule was an object of a rule class that held the particualr boolean oppertaion the rule was using, which state to return, and the stats that would be inlcuded within the rule. 
This meant that in order for the states to switch all that would be required would be to loop through the defined rules within the state and return a new state if they were hit. Rather than having a large amount of condtions for switching within the state 
the state could just contain the functionaility of the behaviour.  

<img width="1910" height="1075" alt="image" src="https://github.com/user-attachments/assets/96cc02de-b466-43c3-a7e2-258074069bd4" />

Behaviour Tree - The behaviour tree makes use of the 4 base states from the FSM but modified to use the BT.
It uses facts to do actions such as attacking happening when the three facts of us being in range, having health within the safety or minor threshold and ammo not being critical. 
Searching is the default action in the BT and only activates when none of the other actions happen.
There is also a get pickup action which with the other ai techniques is implemented into search but we’ve kept it separate here to give us more control over the tank and so that we can use it in other actions like retreat.
Retreat for the BT has the additional functionality of being able to pickup resources whilst running away giving the tank a bit more survivability.

<img width="1012" height="711" alt="image" src="https://github.com/user-attachments/assets/508e1ab0-ccc1-4ec7-a98a-130e69100fed" />



FSM + RBS + Behaviour Tree -  This system was desgined to combine the more complex behaviours that could be generated with a behaviour tree system with the previous system with the behaviour tree system 
allowing us to define multiple indivual actions that would take place in sequence that would all have there own indidvual state such as success, failure, etc and these actions would often be related to a particualr operation 
that allowed us to define when the particualr state that a sequnce of actions or indivual action was associated with should switch by checking its rules(as this system also used the RBS). This system allowed for 
tighter control over each indivual action of the AI tank and allowed us to better expand our current behaviours defined in the previous systems above. 


<img width="1446" height="720" alt="image" src="https://github.com/user-attachments/assets/32f916d9-6291-4855-8d2a-d4aa44a34cec" />


### Additional States 
As mentioned for the FSM, it has 3 additional states that the other AI techniques do not have and thewy are the following.

Ambush - The ambush state activates when after 15 seconds of not finding anything, the tank stops and rotates the turret constantly in circles for another 15 seconds using sine and cosine. Looking for the enemy tank or any consumables, if we see the enemy tank we transition into attack and then check if we are good on resources to attack or retreat. If we see a consumable, we store its position and once we exit the state we flick back to its location and collect it if it hasn’t despawned. 

<img width="212" height="232" alt="Ambus" src="https://github.com/user-attachments/assets/3563a512-fd8b-4b9a-b0fe-498f85d3f50e" />

Wait - The wait state uses the global transition context so it has access to the other states and we know the previous state that we were in before we entered the wait state. Which we then use to set the timers for the specific state. It also looks for a defined object by rotating the turret to a specific position for a defined time. For example, with the retreat state after we have lost vision of the enemy we wait for 0.5 seconds turning the turret towards the last known location of the enemy.

<img width="284" height="400" alt="Wait" src="https://github.com/user-attachments/assets/fb83f1aa-ea3b-4ec0-96ad-96a4250ec501" />

Dodge - The dodge state activates from the chase state after we are within a certain range of the enemy. It gets the location of the enemy as we see them, adds an offset of sine and cosine and then moves the tank to the location. During this time the enemy tank is shooting at us but is missing because it can’t lead its shot so it’s wasting ammo. When we do go into attack, we get the first shot off so we always win the engagement. 

<img width="426" height="338" alt="Dodge" src="https://github.com/user-attachments/assets/c1fa1ef9-961d-4da7-a6e9-900dff0de0ca" />













