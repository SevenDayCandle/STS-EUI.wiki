## Using Effekseer

**Setting up your animations**

This library reads Effekseer animations exported with the .efk format. In the Effekseer tool, you can create .efk files by using the Files -> Export -> Default Format command. Any images or subfolders that the effect needs to load must be in the same folder as your .efk file.

The tool, as well as more detailed tutorials on creating animations, can be found here: https://effekseer.github.io/en/

**Animations**

To start an animation, call STSEffekseerManager.Play. This should ideally be done in an AbstractGameEffect when it is first created:
```
        Vector2 position = new Vector2(x,y); // Coordinates to play your effect at
        Vector3 rotation = new Vector3(0,0,0); // How much the animation should be rotated. Note that these coordinates should be given in radians, not degrees
        String key; // Internal path to your .efk animation
        int handle = STSEffekseerManager.Play(key, position, rotation);
```
This call returns an Effekseer handle that you can use to check on the status of the animation or modify its parameters. The following command below executes a command when your animation finishes. 
```
    public void update() {
            if (handle != null && !STSEffekseerManager.Exists(handle)) {
                //Do something here when your animation completes
            }
    }
```

## Other Effekseer Functions

- `STSEffekseerManager.SetPosition(int x, int y)`: Change the position of an existing animation to the coordinates (x,y)
- `STSEffekseerManager.Stop(int key)`: Stop the animation with the handle 'key'
