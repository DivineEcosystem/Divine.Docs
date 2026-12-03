# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel"></a> Class CMsgClientToGCDarkCarnivalPurchaseBlessingLevel

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalPurchaseBlessingLevel : IMessage<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel>, IEquatable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel>, IDeepCloneable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalPurchaseBlessingLevel](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevel.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\>, 
[IEquatable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\>\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel, params CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel__ctor"></a> CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\(\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevel()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_"></a> CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevel(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseBlessingLevel](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevel.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_CurrentLevelFieldNumber"></a> CurrentLevelFieldNumber

```csharp
public const int CurrentLevelFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_NumLevelsFieldNumber"></a> NumLevelsFieldNumber

```csharp
public const int NumLevelsFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_CurrentLevel"></a> CurrentLevel

```csharp
public uint CurrentLevel { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_HasCurrentLevel"></a> HasCurrentLevel

```csharp
public bool HasCurrentLevel { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_HasNumLevels"></a> HasNumLevels

```csharp
public bool HasNumLevels { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_NumLevels"></a> NumLevels

```csharp
public uint NumLevels { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalPurchaseBlessingLevel> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalPurchaseBlessingLevel](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevel.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_ClearCurrentLevel"></a> ClearCurrentLevel\(\)

```csharp
public void ClearCurrentLevel()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_ClearNumLevels"></a> ClearNumLevels\(\)

```csharp
public void ClearNumLevels()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevel Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalPurchaseBlessingLevel](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevel.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_"></a> Equals\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseBlessingLevel](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevel.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalPurchaseBlessingLevel other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseBlessingLevel](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevel.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevel_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

