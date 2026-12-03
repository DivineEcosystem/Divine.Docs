# <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings"></a> Class CMsgDarkCarnivalActiveBlessings

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgDarkCarnivalActiveBlessings : IMessage<CMsgDarkCarnivalActiveBlessings>, IEquatable<CMsgDarkCarnivalActiveBlessings>, IDeepCloneable<CMsgDarkCarnivalActiveBlessings>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)

#### Implements

IMessage<CMsgDarkCarnivalActiveBlessings\>, 
[IEquatable<CMsgDarkCarnivalActiveBlessings\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgDarkCarnivalActiveBlessings\>, 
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
[EnumerableExtensions.In<CMsgDarkCarnivalActiveBlessings\>\(CMsgDarkCarnivalActiveBlessings, params CMsgDarkCarnivalActiveBlessings\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings__ctor"></a> CMsgDarkCarnivalActiveBlessings\(\)

```csharp
public CMsgDarkCarnivalActiveBlessings()
```

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings__ctor_Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_"></a> CMsgDarkCarnivalActiveBlessings\(CMsgDarkCarnivalActiveBlessings\)

```csharp
public CMsgDarkCarnivalActiveBlessings(CMsgDarkCarnivalActiveBlessings other)
```

#### Parameters

`other` [CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_AccountIdFieldNumber"></a> AccountIdFieldNumber

```csharp
public const int AccountIdFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_BlessingIdsFieldNumber"></a> BlessingIdsFieldNumber

```csharp
public const int BlessingIdsFieldNumber = 3
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_BlessingLevelFieldNumber"></a> BlessingLevelFieldNumber

```csharp
public const int BlessingLevelFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_AccountId"></a> AccountId

```csharp
public uint AccountId { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_BlessingIds"></a> BlessingIds

```csharp
public RepeatedField<int> BlessingIds { get; }
```

#### Property Value

 RepeatedField<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_BlessingLevel"></a> BlessingLevel

```csharp
public uint BlessingLevel { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_HasAccountId"></a> HasAccountId

```csharp
public bool HasAccountId { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_HasBlessingLevel"></a> HasBlessingLevel

```csharp
public bool HasBlessingLevel { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_Parser"></a> Parser

```csharp
public static MessageParser<CMsgDarkCarnivalActiveBlessings> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_ClearAccountId"></a> ClearAccountId\(\)

```csharp
public void ClearAccountId()
```

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_ClearBlessingLevel"></a> ClearBlessingLevel\(\)

```csharp
public void ClearBlessingLevel()
```

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_Clone"></a> Clone\(\)

```csharp
public CMsgDarkCarnivalActiveBlessings Clone()
```

#### Returns

 [CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_Equals_Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_"></a> Equals\(CMsgDarkCarnivalActiveBlessings\)

```csharp
public bool Equals(CMsgDarkCarnivalActiveBlessings other)
```

#### Parameters

`other` [CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_MergeFrom_Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_"></a> MergeFrom\(CMsgDarkCarnivalActiveBlessings\)

```csharp
public void MergeFrom(CMsgDarkCarnivalActiveBlessings other)
```

#### Parameters

`other` [CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgDarkCarnivalActiveBlessings_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

