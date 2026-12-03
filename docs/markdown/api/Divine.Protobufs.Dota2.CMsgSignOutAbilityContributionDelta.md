# <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta"></a> Class CMsgSignOutAbilityContributionDelta

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgSignOutAbilityContributionDelta : IMessage<CMsgSignOutAbilityContributionDelta>, IEquatable<CMsgSignOutAbilityContributionDelta>, IDeepCloneable<CMsgSignOutAbilityContributionDelta>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgSignOutAbilityContributionDelta](Divine.Protobufs.Dota2.CMsgSignOutAbilityContributionDelta.md)

#### Implements

IMessage<CMsgSignOutAbilityContributionDelta\>, 
[IEquatable<CMsgSignOutAbilityContributionDelta\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgSignOutAbilityContributionDelta\>, 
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
[EnumerableExtensions.In<CMsgSignOutAbilityContributionDelta\>\(CMsgSignOutAbilityContributionDelta, params CMsgSignOutAbilityContributionDelta\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta__ctor"></a> CMsgSignOutAbilityContributionDelta\(\)

```csharp
public CMsgSignOutAbilityContributionDelta()
```

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta__ctor_Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_"></a> CMsgSignOutAbilityContributionDelta\(CMsgSignOutAbilityContributionDelta\)

```csharp
public CMsgSignOutAbilityContributionDelta(CMsgSignOutAbilityContributionDelta other)
```

#### Parameters

`other` [CMsgSignOutAbilityContributionDelta](Divine.Protobufs.Dota2.CMsgSignOutAbilityContributionDelta.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_MaxDeltaFieldNumber"></a> MaxDeltaFieldNumber

```csharp
public const int MaxDeltaFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_HasMaxDelta"></a> HasMaxDelta

```csharp
public bool HasMaxDelta { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_MaxDelta"></a> MaxDelta

```csharp
public float MaxDelta { get; set; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_Parser"></a> Parser

```csharp
public static MessageParser<CMsgSignOutAbilityContributionDelta> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgSignOutAbilityContributionDelta](Divine.Protobufs.Dota2.CMsgSignOutAbilityContributionDelta.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_ClearMaxDelta"></a> ClearMaxDelta\(\)

```csharp
public void ClearMaxDelta()
```

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_Clone"></a> Clone\(\)

```csharp
public CMsgSignOutAbilityContributionDelta Clone()
```

#### Returns

 [CMsgSignOutAbilityContributionDelta](Divine.Protobufs.Dota2.CMsgSignOutAbilityContributionDelta.md)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_Equals_Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_"></a> Equals\(CMsgSignOutAbilityContributionDelta\)

```csharp
public bool Equals(CMsgSignOutAbilityContributionDelta other)
```

#### Parameters

`other` [CMsgSignOutAbilityContributionDelta](Divine.Protobufs.Dota2.CMsgSignOutAbilityContributionDelta.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_MergeFrom_Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_"></a> MergeFrom\(CMsgSignOutAbilityContributionDelta\)

```csharp
public void MergeFrom(CMsgSignOutAbilityContributionDelta other)
```

#### Parameters

`other` [CMsgSignOutAbilityContributionDelta](Divine.Protobufs.Dota2.CMsgSignOutAbilityContributionDelta.md)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgSignOutAbilityContributionDelta_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

