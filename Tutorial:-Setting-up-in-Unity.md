This guide will give you the code and instructions necessary to get started with Transition development in Unity.

# 1. Download Transition

Head to the Releases page in this repository and grab the latest version of Transition for Unity. Just unzip the folder and drag it into unity.

# 2. Boilerplate

You will need a little bit of code to actually run your state machines. Create the following classes in your game.

1. **MachineManager**: A MonoBehaviour to instantiate, manage and execute the MachineController.
2. **UnityContext**: An optional but useful class that gives your state machine access to GameObjects, Transforms and anything else important to your game.
3. **UnityMachineController**: Optional unless you use the **UnityContext**. It's only required purpose is to return a **UnityContext**.

```csharp
using UnityEngine;

public class MachineManager : MonoBehaviour
{
   public static MachineManager Singleton { get; private set; }

   public UnityMachineController _machineController;

   [Multiline(10)]
   public string[] MachineDefinitions;

   void Awake()
   {
      Singleton = this;
      _machineController = new UnityMachineController();
      // uncomment the following line and add as many action types as you need compiled
      //_machineController.LoadActions(typeof(YOUR_ACTION_CLASS));
      foreach (var def in MachineDefinitions) {
         _machineController.Compile(def);
      }
   }

   public UnityContext AddMachine(GameObject gameObject, string machineName)
   {
      var context = _machineController.AddMachineInstance(machineName);
      context.Transform = gameObject.transform;
      context.GameObj = gameObject;
      return context;
   }

   public void RemoveMachine(int contextId)
   {
      _machineController.RemoveMachineInstance(contextId);
   }

   private void Update()
   {
      // run all state machines
      _machineController.TickAll();
   }

   public void Message(int contextId, string val, object payload)
   {
      _machineController.SendMessage(val, contextId, null);
   }
}
```
```csharp
using UnityEngine;
using Transition;

public class UnityContext : Context
{
   public Transform Transform;
   public GameObject GameObj;
}
```
```csharp
using Transition;

public class UnityMachineController : MachineController<UnityContext>
{
   public UnityMachineController() : base(500, 5000)
   {
   }

   protected override UnityContext BuildContext()
   {
      return new UnityContext();
   }
}
```

# 3. Create the MachineManager Game Object

Back in Unity create a new Game Object and drag the `MachineManager` script on to it. It should look something like this:

[[https://github.com/bcatcho/transition/blob/master/wiki/images/tutorial_unitysetup_01.png|alt=tutorial_unitysetup_01]]

# 4. Create an Agent MonoBehaviour and GameObject
For this tutorial we will make an Agent that will be powered by a Machine. The class has a couple of functions:

1. Registering itself with the MachineManager
2. Cleaning itself up when destroyed.

It will live on the object that the state machine will control. Create an `Agent` c# script using the code below.

```csharp
using UnityEngine;

public class Agent : MonoBehaviour
{
   public string MachineName;

   public int Id { get; private set; }

   private void Start()
   {
      var context = MachineManager.Singleton.AddMachine(gameObject, MachineName);
      Id = context.ContextId;
   }

   private void OnDestroy()
   {
      MachineManager.Singleton.RemoveMachine(Id);
   }
}
```

Now back in the Unity editor create a new Game Object called Agent_01 and drag the Agent script on to it. Let's also add a Sprite to it so that we can see it. Finally we will scale the Transform by 10 to make it a little larger. The Agent_01 should look like this:

[[https://github.com/bcatcho/transition/blob/master/wiki/images/tutorial_unitysetup_02.png|alt=tutorial_unitysetup_02]]

# 5. Write a Machine Definition

Let's create a very simple state machine that will make the Agent_01 pulse to the rhythm of a sin curve. Here is the definition:

```
@machine pulser -> pulsing

@state pulsing
  @run
    pulse speed:'2' multiplier:'10'
```

Copy and paste this into a new MachineDefinition on the `MachineManager` like so:
[[https://github.com/bcatcho/transition/blob/master/wiki/images/tutorial_unitysetup_03.png|alt=tutorial_unitysetup_03]]

Now on the Agent, we need to tell it to use the `pulser` machine. Do that here:
[[https://github.com/bcatcho/transition/blob/master/wiki/images/tutorial_unitysetup_04.png|alt=tutorial_unitysetup_04]]

Now the agent is setup to pulse, but there is no code to make it pulse yet! Let's create that next.

# 6. Create the 'Pulse' Action

In order for the Machine Definition we created in step 5 to work we must create the logic that powers the `pulse` Action. It is a simple infinitely running Action that takes a speed and multiplier parameter.

Create a new c# class called `Pulse` with this code:
```csharp
using UnityEngine;
using Transition;

public class Pulse : Action<UnityContext>
{
   public float Multiplier { get; set; }

   public float Speed { get; set; }

   protected override TickResult OnTick(UnityContext context)
   {
      var scale = Vector3.one * Multiplier * Mathf.Sin(Time.timeSinceLevelLoad * Speed);
      context.Transform.localScale = scale;
      return TickResult.Yield(); // loop forever
   }
}
```

To make sure this actually works **you must load the Pulse Action** before compiling any Machine definition uses it. Uncomment and modify this line in the `MachineManager` to load the Pulse Action.
[[https://github.com/bcatcho/transition/blob/master/wiki/images/tutorial_unitysetup_05.png|alt=tutorial_unitysetup_05]]

# 7. Watch it work!

All that is left is to press play back in the Unity Editor. Your Game window should look like this:

[[https://github.com/bcatcho/transition/blob/master/wiki/images/tutorial_unitysetup_06.gif|alt=tutorial_unitysetup_06]]

Now this isn't a very interesting State Machine, but now you have all the pieces in place to start exploring. It is recommended to read the documentation or exploring further tutorials (when available).