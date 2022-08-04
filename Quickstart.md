Under construction!

<!-- ## Prerequisites

![Warning! Before you use this plugin...](https://img.shields.io/static/v1?label=WARNING!&message=Before%20you%20use%20this%20plugin...&color=critical&style=for-the-badge)

You **MUST** use Unity's New Input System! 
Unity has come up with a more modern way to handle user inputs and created `com.unity.inputsystem` 
to replace the legacy `Input` class. 
You will have to perform extra steps if you are not using the New Input System.

> [NOTE] It may require much effort to migrate to this plugin if you already have your input detection solution already.

## Add the package

Write the following in your manifest.json:

```json
{
    "dependencies": {
      "com.clpsplug.input-manager": "https://github.com/clpsplug/inputmanager.git?path=Packages/com.clpsplug.input-manager/#base"
    }
}
```

## Disabling the legacy `Input` class

If your project does not use the New Input System, 
**you will be prompted to restart Unity** as soon as you add the package and focus your Unity Editor.
Restart Unity Editor as told. 

After that, you will notice that your script is not compiling anymore or your `EventSystem` GameObjects are throwing an exception up.

### Replace Standalone Input Module

Opening `EventSystem` GameObject in the inspector should reveal this component shown in the figure below.
Click the "Replace with InputSystemUIInputModule" buttons as told, and save the scene. 
You must repeat this step for each scene you have an `EventSystem` GameObject.

[![Deprecated Component](https://i.gyazo.com/aaf697539c2fc95de35dbc13ae528b38.png)](https://gyazo.com/aaf697539c2fc95de35dbc13ae528b38)

## Set up the InputManager

### Define an `Enum`

First, you must create your `enum` to distinguish the keys within the code. 
Each member of the `enum` will represent one action (= one key) within the game.
One `enum` should be used like a group of actions, e.g., there would be a `SystemKeys` enum, and 
its members are `Confirm`, `Back`, `Up`, `Down`, `Right`, and `Left`.

```csharp
public enum SampleKeys
{
    Action,
    Rebind
}
```

### Create your own `KeySettings` for the enum you created

Now, you will create a class that extends `KeySetting<T>`. 
`KeySetting<T>` is a Scriptable Object, so you will also need to create an asset menu for that.
Replace `T` with the enum you have created.

```csharp
using InputManager.Domain;
using UnityEngine;

// This part creates an asset menu for you.
[CreateAssetMenu(fileName = "sample_key_settings", menuName = "Input Manager/Sample Key Settings Asset")]
// This is your Scriptable Object.
public class SampleKeySettings : KeySetting<SampleKeys>
{ }
```

### Create a default keybind using New Input System

The default keybindings are stored as New Input System's asset.  
If you haven't done so, go to Edit > Project Settings… > Input System Package and click Create settings asset.

