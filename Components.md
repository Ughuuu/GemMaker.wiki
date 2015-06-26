#Components
* * *
These are the basic components from the ngeen.

##Animation Component
* * *
Used for animations. It uses spritesheets. One can make spritesheets using [Texture Packer](https://code.google.com/p/libgdx-texturepacker-gui/).
```
#!java
class AnimationComponent{
	UUID resource_id;//id of atlas used
	String page;//id of element used
	int index;//frame to be used( from 0 to n-1)
	Array<AtlasRegion> regions;//all the regions coresponding to the current page, cached
	Sprite sprite;//check libgdx implementation for this...
	boolean draw;
}
```

##Button Component
* * *
Contains state information, used for buttons or checkboxes. It combines with Texture Component to render with offset or with Animation Component to render with differnt frames. It takes the Animation Element from the current page used and assumes the index will go from 0 to states-1.
```
#!java
class ButtonComponent{
	int state, states;//current state, total states
	Vector2 offset;//pressed offset
	boolean down;//true if button is pressed. Also has callback.
}
```

##Camera Component
* * *
The camera through which the scene will be rendered. Only one camera can be activated at one time. Currently only the 2d orthographic camera is used.
```
#!java
class CameraComponent{
	OrthographicCamera cam;//check libgdx implementation for this...
}
```

##Collidable Component
* * *
Uses for implementation [libGDX wrapper for box2D](https://github.com/libgdx/libgdx/wiki/Box2d).
```
#!java
class CollidableComponent{
	Body body;//check box2D implementation for this...
	BodyType type;//check box2D implementation for this...
	Map<String, Collidable> parts;//Collidable parts mapped to names.
	//position, scale and rotation is taken from Transform Component.
}
```
##Collidable Component - Collidable
* * *
Actual Collidable Object used in Collidable Component. One entity can have multiple Collidable Objects.
```
#!java
class Collidable{
	Shape shape;//check box2D implementation for this...
	float density, friction, restitution;
	//position, scale and rotation are taken from Transform Component.
}
```

##Music Component
* * *
Music is an WAV, MP3 or OGG file with a big size, such as main songs. They use [Music](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/audio/Music.html).
```
#!java
class MusicComponent{
	Music music;
	UUID resource_id;
}
```

##Particle Component
* * *
Basic Particle System 2D from [libGDX](https://github.com/libgdx/libgdx/wiki/2D-Particle-Editor).
```
#!java
class ParticleComponent{
	PooledEffect particles;//check libgdx implementation for this...
	int initial_capacity, max_capacity;
	UUID resource_index;//index of actual particle generator. In Resource Component
	boolean draw;
}
```


##Resource Component
* * *
Resources can be [Sound](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html), [Music](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/audio/Music.html), [Texture](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/graphics/Texture.html), [TextureAtlas](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/graphics/g2d/TextureAtlas.html), [BitmapFont](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/graphics/g2d/BitmapFont.html) or [ParticleFile]([BitmapFont](https://github.com/libgdx/libgdx/wiki/2d-particle-effects). They are noted in group manager as "Resource" and in tag manager by their filename with extension(ex "pic.png"). Try thus not to use same filename twice. Even if they are in different files.
```
#!java
class ResourceComponent<T>{
	T resource;//actual resource
	Sring name;
}
```

##Script Component
* * *
Scripts are a way of adding code to entities. Entities can have more than one script.
```
#!java
class ScriptComponent{
	Map<String, Script> scripts;
}
```

##Script Component - Script
* * *
Scripts are a way of adding code to entities. Entities can have more than one script.
```
#!java
class Script{
	boolean enable;
	Entity holder;//holder of this script
	...//CallBacks
}
```
[More](https://bitbucket.org/ughuuu/ngeen/wiki/Scripts)

##Sound Component
* * *
Sounds are WAV, MP3 or OGG files with a small size, such as effects. They use [Sound](http://libgdx.badlogicgames.com/nightlies/docs/api/com/badlogic/gdx/audio/Sound.html).
```
#!java
class SoundComponent{
	Sound sound;
	boolean draw;
	UUID resource_id;
}
```

##Text Component
* * *
With this you can render text on the screen. The position and scale will be used from transform component.
```
#!java
class TextComponent{
	BitmapFont f;
	String text;//text to be rendered
	boolean draw;
	UUID resource_id;
}
```

##Texture Component
* * *
Renders a single image.
```
#!java
class TextureComponent{
	Sprite sprite;
	boolean draw;
	UUID resource_id;
}
```

##Transform Component
* * *
Defines the transform(position, rotation, scale and z-index) of an object.
```
#!java
class TransformComponent{
	Vector3 position;//third component(z) is depth(lower is closer to the camera)
	float rotation;
	Vector2 scale;
}
```
##[back](https://bitbucket.org/ughuuu/ngeen/wiki/Home)