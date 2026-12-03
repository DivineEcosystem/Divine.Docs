# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock"></a> Class CMsgClientToGCDarkCarnivalPurchaseHeroUnlock

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalPurchaseHeroUnlock : IMessage<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock>, IEquatable<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock>, IDeepCloneable<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalPurchaseHeroUnlock](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseHeroUnlock.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\>, 
[IEquatable<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\>\(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock, params CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock__ctor"></a> CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\(\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseHeroUnlock()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_"></a> CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseHeroUnlock(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseHeroUnlock](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseHeroUnlock.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_HeroIdFieldNumber"></a> HeroIdFieldNumber

```csharp
public const int HeroIdFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_HasHeroId"></a> HasHeroId

```csharp
public bool HasHeroId { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_HeroId"></a> HeroId

```csharp
public int HeroId { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalPurchaseHeroUnlock> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalPurchaseHeroUnlock](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseHeroUnlock.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_ClearHeroId"></a> ClearHeroId\(\)

```csharp
public void ClearHeroId()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseHeroUnlock Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalPurchaseHeroUnlock](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseHeroUnlock.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_"></a> Equals\(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseHeroUnlock](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseHeroUnlock.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalPurchaseHeroUnlock other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseHeroUnlock](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseHeroUnlock.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseHeroUnlock_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

