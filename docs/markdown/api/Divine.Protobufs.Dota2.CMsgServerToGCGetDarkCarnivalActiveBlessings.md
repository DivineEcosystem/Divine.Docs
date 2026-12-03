# <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings"></a> Class CMsgServerToGCGetDarkCarnivalActiveBlessings

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgServerToGCGetDarkCarnivalActiveBlessings : IMessage<CMsgServerToGCGetDarkCarnivalActiveBlessings>, IEquatable<CMsgServerToGCGetDarkCarnivalActiveBlessings>, IDeepCloneable<CMsgServerToGCGetDarkCarnivalActiveBlessings>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md)

#### Implements

IMessage<CMsgServerToGCGetDarkCarnivalActiveBlessings\>, 
[IEquatable<CMsgServerToGCGetDarkCarnivalActiveBlessings\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgServerToGCGetDarkCarnivalActiveBlessings\>, 
IBufferMessage, 
IMessage

#### Inherited Members

[object.GetType\(\)](https://learn.microsoft.com/dotnet/api/system.object.gettype), 
[object.ToString\(\)](https://learn.microsoft.com/dotnet/api/system.object.tostring), 
[object.Equals\(object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\)), 
[object.Equals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.equals\#system\-object\-equals\(system\-object\-system\-object\)), 
[object.ReferenceEquals\(object?, object?\)](https://learn.microsoft.com/dotnet/api/system.object.referenceequals), 
[object.GetHashCode\(\)](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)

#### Extension Methods

[ObjectExtensions.Dump\(object?, bool\)](Divine.Extensions.ObjectExtensions.md\#Divine\_Extensions\_ObjectExtensions\_Dump\_System\_Object\_System\_Boolean\_), 
[ObjectExtensions.DumpToConsole\(object?, bool\)](Divine.Extensions.ObjectExtensions.md\#Divine\_Extensions\_ObjectExtensions\_DumpToConsole\_System\_Object\_System\_Boolean\_), 
[ObjectExtensions.DumpToLogDebug\(object?, bool\)](Divine.Extensions.ObjectExtensions.md\#Divine\_Extensions\_ObjectExtensions\_DumpToLogDebug\_System\_Object\_System\_Boolean\_), 
[EnumerableExtensions.In<CMsgServerToGCGetDarkCarnivalActiveBlessings\>\(CMsgServerToGCGetDarkCarnivalActiveBlessings, params CMsgServerToGCGetDarkCarnivalActiveBlessings\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings__ctor"></a> CMsgServerToGCGetDarkCarnivalActiveBlessings\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalActiveBlessings()
```

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings__ctor_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_"></a> CMsgServerToGCGetDarkCarnivalActiveBlessings\(CMsgServerToGCGetDarkCarnivalActiveBlessings\)

```csharp
public CMsgServerToGCGetDarkCarnivalActiveBlessings(CMsgServerToGCGetDarkCarnivalActiveBlessings other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_PlayersFieldNumber"></a> PlayersFieldNumber

```csharp
public const int PlayersFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_Parser"></a> Parser

```csharp
public static MessageParser<CMsgServerToGCGetDarkCarnivalActiveBlessings> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_Players"></a> Players

```csharp
public RepeatedField<CMsgServerToGCGetDarkCarnivalActiveBlessings.Types.Player> Players { get; }
```

#### Property Value

 RepeatedField<[CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md).[Types](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.Types.md).[Player](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.Types.Player.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_Clone"></a> Clone\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalActiveBlessings Clone()
```

#### Returns

 [CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_Equals_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_"></a> Equals\(CMsgServerToGCGetDarkCarnivalActiveBlessings\)

```csharp
public bool Equals(CMsgServerToGCGetDarkCarnivalActiveBlessings other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_MergeFrom_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_"></a> MergeFrom\(CMsgServerToGCGetDarkCarnivalActiveBlessings\)

```csharp
public void MergeFrom(CMsgServerToGCGetDarkCarnivalActiveBlessings other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessings.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessings_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

