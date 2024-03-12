# virtual_pet.Core.Util Namespace

## ItemConverter

### Description
The `ItemConverter` class is a JSON converter for `ItemBase` and its derived types. It handles serialization and deserialization of items.

### Methods
- `CanConvert(Type objectType)`: Determines whether this converter can convert the specified object type.
- `ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)`: Reads JSON from a reader into an object.
- `WriteJson(JsonWriter writer, object value, JsonSerializer serializer)`: Writes JSON to a writer from an object.

## PetConverter

### Description
The `PetConverter` class is a JSON converter for `PetBase` and its derived types. It handles serialization and deserialization of pets.

### Methods
- `ReadJson(JsonReader reader, Type objectType, PetBase existingValue, bool hasExistingValue, JsonSerializer serializer)`: Reads JSON from a reader into a pet object.
- `WriteJson(JsonWriter writer, PetBase value, JsonSerializer serializer)`: Writes JSON to a writer from a pet object.