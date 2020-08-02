ConfigReferences are one of the more complex components of Clyde's structure. They are used to reference external data that might not exist at the time that it's indexed.

Generally speaking, ConfigReferences store one of two reference types:

### Config Reference
A literal reference to a configuration. These are the files stored within `/rsrc/config`. When the `getName()` method is called on this ConfigReference instance, it will return the name of one of the configuration objects. For example, it might return `Haven/East Side/Floor, base/Plate - single 06`. This is not a reference to an actual file, as is obvious. Instead, this references an entry within `tile.dat`.

### File Reference
ConfigReferences that use file references will return a file path relative to the `rsrc` directory when their `getName()` method is called. This is an alternative use of this type that is used to lazily reference a literal Clyde file.