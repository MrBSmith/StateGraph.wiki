The StateGraph is a editor that manage and edit [State](State) transitions in the (StateMachine)[StateMachine] without writing code.

<br>

There is two types of transitions you can create and edit: **connexions** and **standalone triggers**.
Whenever the prerequisites of the transition are fulfilled, the [StateMachine](StateMachine) will automatically change its state accordingly.

**Connexions** consists of a link between two [States](State) with an arrow to indicate the direction of the connexion.
The connexion connects a **Form** [State](State) to a **To** [State](State). 

If the prerequisites are fulfilled, and the *current_state* of the [StateMachine](StateMachine) is the **Form** [State](State) of the connexion.
The [StateMachine](StateMachine) will change its state to the **To** [State](State).

The prerequisites consists of one or more **Events**.
**Events** defines when the connexion should be checked. Its **Trigger** value defines the signal that should be awaited for and the **Emitter Path**  the path to the node emitting the signal, relative to the **From** [State](State). By default the **Emitter Path** will be the path to the root of the scene.




**Connexions conditions & events are checked only when the [StateMachine](StateMachine)'s current_state is the *From* [States](State) of the connexion.**