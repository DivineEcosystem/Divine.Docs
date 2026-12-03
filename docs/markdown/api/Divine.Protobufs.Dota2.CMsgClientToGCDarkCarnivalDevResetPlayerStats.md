# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats"></a> Class CMsgClientToGCDarkCarnivalDevResetPlayerStats

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalDevResetPlayerStats : IMessage<CMsgClientToGCDarkCarnivalDevResetPlayerStats>, IEquatable<CMsgClientToGCDarkCarnivalDevResetPlayerStats>, IDeepCloneable<CMsgClientToGCDarkCarnivalDevResetPlayerStats>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalDevResetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStats.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalDevResetPlayerStats\>, 
[IEquatable<CMsgClientToGCDarkCarnivalDevResetPlayerStats\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalDevResetPlayerStats\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalDevResetPlayerStats\>\(CMsgClientToGCDarkCarnivalDevResetPlayerStats, params CMsgClientToGCDarkCarnivalDevResetPlayerStats\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats__ctor"></a> CMsgClientToGCDarkCarnivalDevResetPlayerStats\(\)

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStats()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_"></a> CMsgClientToGCDarkCarnivalDevResetPlayerStats\(CMsgClientToGCDarkCarnivalDevResetPlayerStats\)

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStats(CMsgClientToGCDarkCarnivalDevResetPlayerStats other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalDevResetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStats.md)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalDevResetPlayerStats> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalDevResetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStats.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStats Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalDevResetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStats.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_"></a> Equals\(CMsgClientToGCDarkCarnivalDevResetPlayerStats\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalDevResetPlayerStats other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalDevResetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStats.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalDevResetPlayerStats\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalDevResetPlayerStats other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalDevResetPlayerStats](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStats.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStats_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

