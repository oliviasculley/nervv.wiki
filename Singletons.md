Singletons are used in NERVV to provide a single authoritative source of information for each scene. Singletons initialize their references in Awake(), so any static references to singletons must be used in Start() or later according to [Unity's order of execution](https://docs.unity3d.com/Manual/ExecutionOrder.html).

* [MachineManager](https://github.com/oliviasculley/nervv/blob/master/Assets/Scripts/MachineManager.cs) - Keeps track of all the machines in the scene. Any script implementing the [IMachine](https://github.com/oliviasculley/nervv/blob/master/Assets/Scripts/Interfaces/IMachine.cs) interface must attempt to add itself to the MachineManager in Start() or later by utilizing
`AddMachine(this)`
and ensuring that it returns true.
* [InputManager](https://github.com/oliviasculley/nervv/blob/master/Assets/Scripts/InputManager.cs) - Keeps track of all the inputs in the scene. Any script implementing the [IInputSource](https://github.com/oliviasculley/nervv/blob/master/Assets/Scripts/Interfaces/IInputSource.cs) interface must attempt to add itself to the InputManager in Start() or later by utilizing
`AddInput(this)`
and ensuring that it returns true.
* [OutputManager](https://github.com/oliviasculley/nervv/blob/master/Assets/Scripts/OutputManager.cs) - Keeps track of all the outputs in the scene. Any script implementing the [IOutputSource](https://github.com/oliviasculley/nervv/blob/master/Assets/Scripts/Interfaces/IOutputSource.cs) interface must attempt to add itself to the OutputManager in Start() or later by utilizing
`AddOutput(this)`
and ensuring that it returns true.