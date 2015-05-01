## Appendix B: Reverse index of tag values

This table provides a quick lookup, allowing any tag in the SWF specification to be found by its tag value.


| TagType   | TagName                       | SWF |
|-----------|-------------------------------|-----|
| 0         | End                           | 1+  |
| 1         | ShowFrame                     | 1+  |
| 2         | DefineShape                   | 1+  |
| 4         | PlaceObject                   | 1+  |
| 5         | RemoveObject                  | 1+  |
| 6         | DefineBits                    | 1+  |
| 7         | DefineButton                  | 1+  |
| 8         | JPEGTables                    | 1+  |
| 9         | SetBackgroundColor            | 1+  |
| 10        | DefineFont                    | 1+  |
| 11        | DefineText                    | 1+  |
| 12        | DoAction                      | 3+  |
| 13        | DefineFontInfo                | 1+  |
| 14        | DefineSound                   | 1+  |
| 15        | StartSound                    | 1+  |
| 17        | DefineButtonSound             | 2+  |
| 18        | SoundStreamHead               | 1+  |
| 19        | SoundStreamBlock              | 1+  |
| 20        | DefineBitsLossless            | 2+  |
| 21        | DefineBitsJPEG2               | 2+  |
| 22        | DefineShape2                  | 2+  |
| 23        | DefineButtonCxform            | 2+  |
| 24        | Protect                       | 2+  |
| 26        | PlaceObject2                  | 3+  |
| 28        | RemoveObject2                 | 3+  |
| 32        | DefineShape3                  | 3+  |
| 33        | DefineText2                   | 3+  |
| 34        | DefineButton2                 | 3+  |
| 35        | DefineBitsJPEG3               | 3+  |
| 36        | DefineBitsLossless2           | 3+  |
| 37        | DefineEditText                | 4+  |
| 39        | DefineSprite                  | 3+  |
| 41        | ProductInfo (undocument tag)  | 1+  |
| 43        | FrameLabel (aka: NamedAnchor) | 3+  |
| 45        | SoundStreamHead2              | 3+  |
| 46        | DefineMorphShape              | 3+  |
| 48        | DefineFont2                   | 3+  |
| 56        | ExportAssets                  | 5+  |
| 57        | ImportAssets                  | 5-7 |
| 58        | EnableDebugger                | 5   |
| 59        | DoInitAction                  | 9+  |
| 60        | DefineVideoStream             | 6+  |
| 61        | VideoFrame                    | 6+  |
| 62        | DefineFontInfo2               | 6+  |
| 64        | EnableDebugger2               | 6+  |
| 65        | ScriptLimits                  | 7+  |
| 66        | SetTabIndex                   | 7+  |
| 69        | FileAttributes                | 8+  |
| 70        | PlaceObject3                  | 8+  |
| 71        | ImportAssets2                 | 8+  |
| 73        | DefineFontAlignZones          | 8+  |
| 74        | CSMTextSettings               | 8+  |
| 75        | DefineFont3                   | 8+  |
| 76        | SymbolClass                   | 9+  |
| 77        | Metadata                      | 1+  |
| 78        | DefineScalingGrid             | 8+  |
| 82        | DoABC                         | 9+  |
| 83        | DefineShape4                  | 8+, 10 |
| 84        | DefineMorphShape2             | 8+  |
| 86        | DefineSceneAndFrameLabelData  | 8+  |
| 87        | DefineBinaryData              | 9+  |
| 88        | DefineFontName                | 9+  |
| 89        | StartSound2                   | 9+  |
| 90        | DefineBitsJPEG4               | 10+ |
| 91        | DefineFont4                   | 10+ |
| 93        | EnableTelemetry               | 9+  |

| ACTION ID | ACTION NAME                   | SWF |
|-----------|-------------------------------|-----|
| 0x00      | ActionEnd                     | 3+  |
| 0x04      | ActionNextFrame               | 3+  |
| 0x05      | ActionPreviousFrame           | 3+  |
| 0x06      | ActionPlay                    | 3+  |
| 0x07      | ActionStop                    | 3+  |
| 0x08      | ActionToggleQuality           | 3+  |
| 0x09      | ActionStopSounds              | 3+  |
| 0x81      | ActionGotoFrame               | 3+  |
| 0x83      | ActionGetURL                  | 3+  |
| 0x8A      | ActionWaitForFrame            | 3+  |
| 0x8B      | ActionSetTarget               | 3+  |
| 0x8C      | ActionGoToLabel               | 3+  |
|           |                               |     |
| 0x0A      | ActionAdd                     | 4+  |
| 0x0B      | ActionSubtract                | 4+  |
| 0x0C      | ActionMultiply                | 4+  |
| 0x0D      | ActionDivide                  | 4+  |
| 0x0E      | ActionEquals                  | 4+  |
| 0x0F      | ActionLess                    | 4+  |
| 0x10      | ActionAnd                     | 4+  |
| 0x11      | ActionOr                      | 4+  |
| 0x12      | ActionNot                     | 4+  |
| 0x13      | ActionStringEquals            | 4+  |
| 0x14      | ActionStringLength            | 4+  |
| 0x15      | ActionStringExtract           | 4+  |
| 0x17      | ActionPop                     | 4+  |
| 0x18      | ActionToInteger               | 4+  |
| 0x1C      | ActionGetVariable             | 4+  |
| 0x1D      | ActionSetVariable             | 4+  |
| 0x20      | ActionSetTarget2              | 4+  |
| 0x21      | ActionStringAdd               | 4+  |
| 0x22      | ActionGetProperty             | 4+  |
| 0x23      | ActionSetProperty             | 4+  |
| 0x24      | ActionCloneSprite             | 4+  |
| 0x25      | ActionRemoveSprite            | 4+  |
| 0x26      | ActionTrace                   | 4+  |
| 0x27      | ActionStartDrag               | 4+  |
| 0x28      | ActionEndDrag                 | 4+  |
| 0x29      | ActionStringLess              | 4+  |
| 0x2D      | ActionFSCommand2              | FlashLiteOnly |
| 0x30      | ActionRandomNumber            | 4+  |
| 0x31      | ActionMBStringLength          | 4+  |
| 0x32      | ActionCharToAscii             | 4+  |
| 0x33      | ActionAsciiToChar             | 4+  |
| 0x34      | ActionGetTime                 | 4+  |
| 0x35      | ActionMBStringExtract         | 4+  |
| 0x36      | ActionMBCharToAscii           | 4+  |
| 0x37      | ActionMBAsciiToChar           | 4+  |
| 0x8D      | ActionWaitForFrame2           | 4+  |
| 0x96      | ActionPush                    | 4+  |
| 0x99      | ActionJump                    | 4+  |
| 0x9A      | ActionGetURL2                 | 4+  |
| 0x9D      | ActionIf                      | 4+  |
| 0x9E      | ActionCall                    | 4+  |
| 0x9F      | ActionGotoFrame2              | 4+  |
|           |                               |     |
| 0x3A      | ActionDelete                  | 5+  |
| 0x3B      | ActionDelete2                 | 5+  |
| 0x3C      | ActionDefineLocal             | 5+  |
| 0x3D      | ActionCallFunction            | 5+  |
| 0x3E      | ActionReturn                  | 5+  |
| 0x3F      | ActionModulo                  | 5+  |
| 0x40      | ActionNewObject               | 5+  |
| 0x41      | ActionDefineLocal2            | 5+  |
| 0x42      | ActionInitArray               | 5+  |
| 0x43      | ActionInitObject              | 5+  |
| 0x44      | ActionTypeOf                  | 5+  |
| 0x45      | ActionTargetPath              | 5+  |
| 0x46      | ActionEnumerate               | 5+  |
| 0x47      | ActionAdd2                    | 5+  |
| 0x48      | ActionLess2                   | 5+  |
| 0x49      | ActionEquals2                 | 5+  |
| 0x4A      | ActionToNumber                | 5+  |
| 0x4B      | ActionToString                | 5+  |
| 0x4C      | ActionPushDuplicate           | 5+  |
| 0x4D      | ActionStackSwap               | 5+  |
| 0x4E      | ActionGetMember               | 5+  |
| 0x4F      | ActionSetMember               | 5+  |
| 0x50      | ActionIncrement               | 5+  |
| 0x51      | ActionDecrement               | 5+  |
| 0x52      | ActionCallMethod              | 5+  |
| 0x53      | ActionNewMethod               | 5+  |
| 0x60      | ActionBitAnd                  | 5+  |
| 0x61      | ActionBitOr                   | 5+  |
| 0x62      | ActionBitXor                  | 5+  |
| 0x63      | ActionBitLShift               | 5+  |
| 0x64      | ActionBitRShift               | 5+  |
| 0x65      | ActionBitURShift              | 5+  |
| 0x87      | ActionStoreRegister           | 5+  |
| 0x88      | ActionConstantPool            | 5+  |
| 0x94      | ActionWith                    | 5+  |
| 0x9B      | ActionDefineFunction          | 5+  |
|           |                               |     |
| 0x54      | ActionInstanceOf              | 6+  |
| 0x55      | ActionEnumerate2              | 6+  |
| 0x66      | ActionStrictEquals            | 6+  |
| 0x67      | ActionGreater                 | 6+  |
| 0x68      | ActionStringGreater           | 6+  |
|           |                               |     |
| 0x2A      | ActionThrow                   | 7+  |
| 0x2B      | ActionCastOp                  | 7+  |
| 0x2C      | ActionImplementsOp            | 7+  |
| 0x69      | ActionExtends                 | 7+  |
| 0x8E      | ActionDefineFunction2         | 7+  |
| 0x8F      | ActionTry                     | 7+  |


