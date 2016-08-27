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

[[https://github.com/username/repository/blob/master/wiki/images/tutorial_unitysetup_01.png|alt=tutorial_unitysetup_01]]

# 4. Create an Agent
For this tutorial we will make an Agent class that will be powered by a Machine. The class has a couple of functions:

1. Registering itself with the MachineManager
2. Cleaning itself up when dead.

It will live on the object that the state machine will control.

```csharp
using UnityEngine;

public class Agent : MonoBehaviour
{
   public string MachineName;
   public int Id;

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