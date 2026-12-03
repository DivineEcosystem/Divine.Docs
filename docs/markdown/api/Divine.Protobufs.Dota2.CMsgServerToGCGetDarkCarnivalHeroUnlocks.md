# <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks"></a> Class CMsgServerToGCGetDarkCarnivalHeroUnlocks

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgServerToGCGetDarkCarnivalHeroUnlocks : IMessage<CMsgServerToGCGetDarkCarnivalHeroUnlocks>, IEquatable<CMsgServerToGCGetDarkCarnivalHeroUnlocks>, IDeepCloneable<CMsgServerToGCGetDarkCarnivalHeroUnlocks>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgServerToGCGetDarkCarnivalHeroUnlocks](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocks.md)

#### Implements

IMessage<CMsgServerToGCGetDarkCarnivalHeroUnlocks\>, 
[IEquatable<CMsgServerToGCGetDarkCarnivalHeroUnlocks\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgServerToGCGetDarkCarnivalHeroUnlocks\>, 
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
[EnumerableExtensions.In<CMsgServerToGCGetDarkCarnivalHeroUnlocks\>\(CMsgServerToGCGetDarkCarnivalHeroUnlocks, params CMsgServerToGCGetDarkCarnivalHeroUnlocks\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks__ctor"></a> CMsgServerToGCGetDarkCarnivalHeroUnlocks\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocks()
```

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks__ctor_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_"></a> CMsgServerToGCGetDarkCarnivalHeroUnlocks\(CMsgServerToGCGetDarkCarnivalHeroUnlocks\)

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocks(CMsgServerToGCGetDarkCarnivalHeroUnlocks other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalHeroUnlocks](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocks.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_AccountIdFieldNumber"></a> AccountIdFieldNumber

```csharp
public const int AccountIdFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_AccountId"></a> AccountId

```csharp
public uint AccountId { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_HasAccountId"></a> HasAccountId

```csharp
public bool HasAccountId { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_Parser"></a> Parser

```csharp
public static MessageParser<CMsgServerToGCGetDarkCarnivalHeroUnlocks> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgServerToGCGetDarkCarnivalHeroUnlocks](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocks.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_ClearAccountId"></a> ClearAccountId\(\)

```csharp
public void ClearAccountId()
```

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_Clone"></a> Clone\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocks Clone()
```

#### Returns

 [CMsgServerToGCGetDarkCarnivalHeroUnlocks](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocks.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_Equals_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_"></a> Equals\(CMsgServerToGCGetDarkCarnivalHeroUnlocks\)

```csharp
public bool Equals(CMsgServerToGCGetDarkCarnivalHeroUnlocks other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalHeroUnlocks](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocks.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_MergeFrom_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_"></a> MergeFrom\(CMsgServerToGCGetDarkCarnivalHeroUnlocks\)

```csharp
public void MergeFrom(CMsgServerToGCGetDarkCarnivalHeroUnlocks other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalHeroUnlocks](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocks.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocks_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

