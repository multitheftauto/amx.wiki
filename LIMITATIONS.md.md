## Limitations

Even though *amx* offers a high level of compatibility, not everything is perfect. Below is a list of limitations that may or may not be addressed in later versions of *amx* and Multi Theft Auto.

The following functions will require certain resources installed to have effect when called:
- **DisableInteriorEnterExits**
  - disable enex markers implemented by [interiors](../../mtasa-resources/tree/master/%5Bgameplay%5D/interiors) resource, otherwise they are always disabled)
- **SendDeathMessage**
  - invoke graphical death messages from [killmessages](../../mtasa-resources/tree/master/%5Bgameplay%5D/killmessages) resource)

The following features are currently not implemented and will have no effect when used:
- **NPC related functions**
  - StartRecordingPlayerData
  - StopRecordingPlayerData
- **Object material and text**
  - SetObjectMaterial
  - SetObjectMaterialText
- **TextDraw preview**
  - TextDrawSetPreviewModel
  - TextDrawSetPreviewRot
  - TextDrawSetPreviewVehCol
- **Camera target functions**
  - EnablePlayerCameraTarget
- **Stunt bonus functionality**
  - EnableStuntBonusForAll
  - EnableStuntBonusForPlayer