# Sprites and Movie Clips

A sprite corresponds to a movie clip in the Adobe Flash authoring application.
It is a SWF file contained within another SWF file,
and supports many of the features of a regular SWF file, such as the following:

- Most of the control tags that can be used in the main file.
- A timeline that can stop, start, and play independently of the main file.
- A streaming sound track that is automatically mixed with the main sound track.

A sprite object is defined with a DefineSprite tag.
It consists of a character ID, a frame count, and a series of control tags.
Definition tags (such as DefineShape) are not allowed in the DefineSprite tag.
All of the characters that control tags refer to in the sprite must be defined outside the sprite,
and before the DefineSprite tag.

Once defined, a sprite is displayed with a PlaceObject2 tag in the main file.
The transform (specified in PlaceObject) is concatenated with the transforms of objects placed inside the sprite.
These objects behave like children of the sprite, so when the sprite is moved,
the objects inside the sprite move too.
Similarly, when the sprite is scaled or rotated, the child objects are also scaled or rotated.
A sprite object stops playing automatically when it is removed from the display list.

## Sprite names

When a sprite is placed on the display list, it can be given a name with the PlaceObject2 tag.
This name is used to identify the sprite so that the main file (or other sprites) can perform actions inside the sprite.
This is achieved with the SetTarget action (see ActionSetTarget).

For example, say a sprite object is placed in the main file with the name "spinner".
The main file can send this sprite to the first frame in its timeline with the following action sequence:

1. SetTarget "spinner"
2. GotoFrame zero
3. SetTarget "" (empty string)
4. End of actions. (Action code = 0)

Note: All actions following SetTarget “spinner” apply to the spinner object until SetTarget “”,
which sets the action context back to the main file.

The SWF file format supports placing sprites within sprites,
which can lead to complex hierarchies of objects.
To handle this complexity, the SWF file format uses a naming convention similar to that used by file systems to identify sprites.

For example, the following outline shows four sprites defined within the main file:

```
MainMovie.swf
   SpriteA (name: Jack)
      SpriteA1 (name: Bert)
      SpriteA2 (name: Ernie)
   SpriteB (name: Jill)
```

The following SetTarget paths identify the preceding sprites:

- /Jack targets SpriteA from the main file.
- ../ targets the main file from SpriteA.
- /Jack/Bert targets SpriteA1 from any other sprite or the main file.
- Bert targets SpriteA1 from SpriteA.
- ../Ernie targets SpriteA2 from SpriteA1.
- ../../Jill targets SpriteB from SpriteA1.

## DefineSprite

The DefineSprite tag defines a sprite character.
It consists of a character ID and a frame count, followed by a series of control tags.
The sprite is terminated with an End tag.

The length specified in the Header reflects the length of the entire DefineSprite tag,
including the ControlTags field.

Definition tags (such as DefineShape) are not allowed in the DefineSprite tag.
All of the characters that control tags refer to in the sprite must be defined in the main body of the file before the sprite is defined.

| field                     | type              | SWF |             |
|---------------------------|-------------------|-----|-------------|
| Header                    | RECORDHEADER      | 3+  | TagType = 39 |
| Sprite ID                 | UI16              | 3+  | Character ID of sprite |
| FrameCount                | UI16              | 3+  | Number of frames in sprite |
| ControlTags               | TAG[one or more]  | 3+  | A series of tags |

The following tags are valid within a DefineSprite tag:

- ShowFrame
- PlaceObject
- PlaceObject2
- RemoveObject
- RemoveObject2
- All Actions (see Actions)
- StartSound
- FrameLabel
- SoundStreamHead
- SoundStreamHead2
- SoundStreamBlock
- End
