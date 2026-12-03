# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats"></a> Class CMsgClientToGCDarkCarnivalGetPlayerStats

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalGetPlayerStats : IMessage<CMsgClientToGCDarkCarnivalGetPlayerStats>, IEquatable<CMsgClientToGCDarkCarnivalGetPlayerStats>, IDeepCloneable<CMsgClientToGCDarkCarnivalGetPlayerStats>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalGetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStats.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalGetPlayerStats\>, 
[IEquatable<CMsgClientToGCDarkCarnivalGetPlayerStats\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalGetPlayerStats\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalGetPlayerStats\>\(CMsgClientToGCDarkCarnivalGetPlayerStats, params CMsgClientToGCDarkCarnivalGetPlayerStats\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats__ctor"></a> CMsgClientToGCDarkCarnivalGetPlayerStats\(\)

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStats()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_"></a> CMsgClientToGCDarkCarnivalGetPlayerStats\(CMsgClientToGCDarkCarnivalGetPlayerStats\)

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStats(CMsgClientToGCDarkCarnivalGetPlayerStats other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalGetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStats.md)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalGetPlayerStats> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalGetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStats.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStats Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalGetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStats.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_"></a> Equals\(CMsgClientToGCDarkCarnivalGetPlayerStats\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalGetPlayerStats other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalGetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStats.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalGetPlayerStats\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalGetPlayerStats other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalGetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStats.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStats_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

