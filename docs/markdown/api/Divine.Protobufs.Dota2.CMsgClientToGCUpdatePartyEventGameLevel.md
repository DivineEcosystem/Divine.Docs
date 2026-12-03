# <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel"></a> Class CMsgClientToGCUpdatePartyEventGameLevel

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCUpdatePartyEventGameLevel : IMessage<CMsgClientToGCUpdatePartyEventGameLevel>, IEquatable<CMsgClientToGCUpdatePartyEventGameLevel>, IDeepCloneable<CMsgClientToGCUpdatePartyEventGameLevel>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCUpdatePartyEventGameLevel](Divine.Protobufs.Dota2.CMsgClientToGCUpdatePartyEventGameLevel.md)

#### Implements

IMessage<CMsgClientToGCUpdatePartyEventGameLevel\>, 
[IEquatable<CMsgClientToGCUpdatePartyEventGameLevel\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCUpdatePartyEventGameLevel\>, 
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
[EnumerableExtensions.In<CMsgClientToGCUpdatePartyEventGameLevel\>\(CMsgClientToGCUpdatePartyEventGameLevel, params CMsgClientToGCUpdatePartyEventGameLevel\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel__ctor"></a> CMsgClientToGCUpdatePartyEventGameLevel\(\)

```csharp
public CMsgClientToGCUpdatePartyEventGameLevel()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel__ctor_Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_"></a> CMsgClientToGCUpdatePartyEventGameLevel\(CMsgClientToGCUpdatePartyEventGameLevel\)

```csharp
public CMsgClientToGCUpdatePartyEventGameLevel(CMsgClientToGCUpdatePartyEventGameLevel other)
```

#### Parameters

`other` [CMsgClientToGCUpdatePartyEventGameLevel](Divine.Protobufs.Dota2.CMsgClientToGCUpdatePartyEventGameLevel.md)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCUpdatePartyEventGameLevel> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCUpdatePartyEventGameLevel](Divine.Protobufs.Dota2.CMsgClientToGCUpdatePartyEventGameLevel.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCUpdatePartyEventGameLevel Clone()
```

#### Returns

 [CMsgClientToGCUpdatePartyEventGameLevel](Divine.Protobufs.Dota2.CMsgClientToGCUpdatePartyEventGameLevel.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_Equals_Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_"></a> Equals\(CMsgClientToGCUpdatePartyEventGameLevel\)

```csharp
public bool Equals(CMsgClientToGCUpdatePartyEventGameLevel other)
```

#### Parameters

`other` [CMsgClientToGCUpdatePartyEventGameLevel](Divine.Protobufs.Dota2.CMsgClientToGCUpdatePartyEventGameLevel.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_"></a> MergeFrom\(CMsgClientToGCUpdatePartyEventGameLevel\)

```csharp
public void MergeFrom(CMsgClientToGCUpdatePartyEventGameLevel other)
```

#### Parameters

`other` [CMsgClientToGCUpdatePartyEventGameLevel](Divine.Protobufs.Dota2.CMsgClientToGCUpdatePartyEventGameLevel.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCUpdatePartyEventGameLevel_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

