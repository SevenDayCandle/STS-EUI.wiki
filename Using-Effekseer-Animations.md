## Using Effekseer

**Setting up your animations**

This library reads Effekseer animations exported with the .efk format. In the Effekseer tool, you can create .efk files by using the Files -> Export -> Default Format command. Any images or subfolders that the effect needs to load must be in the same folder as your .efk file.

The tool, as well as more detailed tutorials on creating animations, can be found here: https://effekseer.github.io/en/

**Animations**

To start an animation, call STSEffekseerManager.play. This should ideally be done in an AbstractGameEffect when it is first created:
```
        Vector2 position = new Vector2(x,y); // Coordinates to play your effect at
        Vector3 rotation = new Vector3(0,0,0); // How much the animation should be rotated. Note that these coordinates should be given in radians, not degrees
        String key; // Internal path to your .efk animation
        int handle = STSEffekseerManager.play(key, position, rotation);
        STSEffekseerManager.register(key) // Register your resource with the debug menu to play it ad-hoc later on
```
This call returns an Effekseer handle that you can use to check on the status of the animation or modify its parameters. The following command below executes a command when your animation finishes. 
```
    public void update() {
            if (handle != null && !STSEffekseerManager.exists(handle)) {
                //Do something here when your animation completes
            }
    }
```

## Other Effekseer Functions

- `STSEffekseerManager.register(String path)`: Add the Effekseer file at the specified path to the debug menu. This menu can be accessed by enabling the ImGUI overlay (Shift + E when MTS is run with the --imgui command), and it allows you to play your registering effects at any time.
- `STSEffekseerManager.modify(int key, Vector2 position, Vector3 rotation, Vector3 scale, float[] color)`: Change the properties of the animation with the handle 'key'.
  - Vector2 and Vector3 are LibGDX classes
  - float[] MUST be an array of size 4, where the values correspond to the color's R, G, B, and A value in the range of 0-255
- `STSEffekseerManager.stop(int key)`: Stop the animation with the handle 'key'
