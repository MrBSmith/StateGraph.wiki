The StateGraph is a editor that manage and edit [State](State) transitions in the (StateMachine)[StateMachine] without writing code.

<br>

There is two types of transitions you can create and edit: **connexions** and **standalone triggers**.
Whenever the prerequisites of the transition are fulfilled, the [StateMachine](StateMachine) will automatically change its state accordingly.

<br>

## Connexions

**Connexions** consists of a link between two [States](State) with an arrow to indicate the direction of the connexion.
The connexion connects a **From** [State](State) to a **To** [State](State). 

You can add them by right clicking on a State Node in the graph, dragging and releasing the click on the destination node.

![image](https://user-images.githubusercontent.com/34774144/169609372-393d8e5d-8b24-43b5-9171-f69d8cbafda0.png)

If the prerequisites are fulfilled, and the *current_state* of the [StateMachine](StateMachine) is the **Form** [State](State) of the connexion.
The [StateMachine](StateMachine) will change its state to the **To** [State](State).

<br>

## Events & Conditions

You can edit a connexion by clicking on it, and then


The prerequisites consists of one or more **Events**.
**Events** defines when the connexion should be checked. Its **Trigger** value defines the signal that should be awaited for and the **Emitter Path**,  the path to the node emitting the signal, relative to the **From** [State](State). By default the **Emitter Path** will be the path to the root of the scene.

If the **Trigger** is set to `process` the event will be check at each physics tick.

**Events** can also carry as many **Conditions** you want.
**Conditions** consists of a *Condition* String that must be a condition you would write in GDscript like `velocity.y > 0.0` for exemple.
**Conditions** also have a **Path** that defines to which node the condition should be asked to. By default the path is the path to the root of the scene too.

![image](https://user-images.githubusercontent.com/34774144/169609590-d5f37e57-9fe6-4a3d-ae55-68c901c44ddf.png)


Whenever an **Event** is called, if all its conditions are true; the [StateMachine](StateMachine) will operate the transition.

A connexion might carry multiples **Events**. Only one need to be fullfiled at a time for the transition to operate.

The way this system is designed prevents you from making too much spaghetti with your graph, as only one connexion can carry all the events & conditions you need.


<br>


**Connexions conditions & events are checked only when the [StateMachine](StateMachine)'s current_state is the *From* [States](State) of the connexion.**

<br>

## Standalone Triggers

**Standalone triggers** works in a very similar way connexions does.
It uses the same event & conditions system, but the difference is that their **Events** are triggered, no matter what state the [StateMachine](StateMachine) is in.


You can add them by selecting a State node in the graph, then clicking the *Add standalone trigger* button a the top left of the **GraphEditor**.

![image](https://user-images.githubusercontent.com/34774144/169610552-4e70b7b4-5030-492c-a4e4-486123848814.png)

Once you have done that, an icon will appear on the top left corner of the state node. If you select it, you can edit the standalone trigger exactly the same way you would for connexions.

![image](https://user-images.githubusercontent.com/34774144/169612257-4af27ee7-5f9a-454c-b96b-45bc5ebba4a4.png)

