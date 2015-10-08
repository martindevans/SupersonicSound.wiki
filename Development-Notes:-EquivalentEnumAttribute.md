Part of what SupersonicSound does is to wrap FMOD enums (with ugly, non C# names) with C# enums with much nicer names. For example:

```
//FMOD enum
enum OUTPUTTYPE
{
    AUTODETECT
}

//C# enum
public enum OutputType
{
    AutoDetect  = OUTPUTTYPE.AUTODETECT
}
```

SupersonicSound includes an enum to help do this task; *EquivalentEnumAttribute*. The EquivalentEnumAttribute indicates that two enums should have all the same members, when SSS is loaded (with a debug build) it will check all types decorated with this attribute and throw an exception indicating a programmer error. This is particularly useful when upgrading FMOD - any new enum values included in FMOD will cause all tests to fail until enums are updated correctly.

### Ignoring Values

Some enums will have values which you do *not* want to include in SupersonicSound. For example the OUTPUTTYPE enum includes some values only for consoles, since SSS does not currently support any consoles these values are pointless. You can pass in an array of names to ignore:

```
[EquivalentEnum(typeof(OUTPUTTYPE),
  "XBOX360",  //
  "PS3",      // I don't anticipate this code running on any consoles, but these can be easily added if needed
  "WIIU",     //
  "AUDIOOUT", // <-- PS4+Vita

  "MAX"       // Denotes the last item in the enum, don't need this
)]
```