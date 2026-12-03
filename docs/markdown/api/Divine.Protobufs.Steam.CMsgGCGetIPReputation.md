# <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation"></a> Class CMsgGCGetIPReputation

Namespace: [Divine.Protobufs.Steam](Divine.Protobufs.Steam.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgGCGetIPReputation : IMessage<CMsgGCGetIPReputation>, IEquatable<CMsgGCGetIPReputation>, IDeepCloneable<CMsgGCGetIPReputation>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgGCGetIPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation.md)

#### Implements

IMessage<CMsgGCGetIPReputation\>, 
[IEquatable<CMsgGCGetIPReputation\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgGCGetIPReputation\>, 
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
[EnumerableExtensions.In<CMsgGCGetIPReputation\>\(CMsgGCGetIPReputation, params CMsgGCGetIPReputation\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation__ctor"></a> CMsgGCGetIPReputation\(\)

```csharp
public CMsgGCGetIPReputation()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation__ctor_Divine_Protobufs_Steam_CMsgGCGetIPReputation_"></a> CMsgGCGetIPReputation\(CMsgGCGetIPReputation\)

```csharp
public CMsgGCGetIPReputation(CMsgGCGetIPReputation other)
```

#### Parameters

`other` [CMsgGCGetIPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation.md)

## Fields

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_IpsFieldNumber"></a> IpsFieldNumber

```csharp
public const int IpsFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_LabelsFieldNumber"></a> LabelsFieldNumber

```csharp
public const int LabelsFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_SensitivityFieldNumber"></a> SensitivityFieldNumber

```csharp
public const int SensitivityFieldNumber = 3
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_HasSensitivity"></a> HasSensitivity

```csharp
public bool HasSensitivity { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Ips"></a> Ips

```csharp
public RepeatedField<uint> Ips { get; }
```

#### Property Value

 RepeatedField<[uint](https://learn.microsoft.com/dotnet/api/system.uint32)\>

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Labels"></a> Labels

```csharp
public RepeatedField<int> Labels { get; }
```

#### Property Value

 RepeatedField<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Parser"></a> Parser

```csharp
public static MessageParser<CMsgGCGetIPReputation> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgGCGetIPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation.md)\>

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Sensitivity"></a> Sensitivity

```csharp
public int Sensitivity { get; set; }
```

#### Property Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Methods

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_ClearSensitivity"></a> ClearSensitivity\(\)

```csharp
public void ClearSensitivity()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Clone"></a> Clone\(\)

```csharp
public CMsgGCGetIPReputation Clone()
```

#### Returns

 [CMsgGCGetIPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation.md)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Equals_Divine_Protobufs_Steam_CMsgGCGetIPReputation_"></a> Equals\(CMsgGCGetIPReputation\)

```csharp
public bool Equals(CMsgGCGetIPReputation other)
```

#### Parameters

`other` [CMsgGCGetIPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_MergeFrom_Divine_Protobufs_Steam_CMsgGCGetIPReputation_"></a> MergeFrom\(CMsgGCGetIPReputation\)

```csharp
public void MergeFrom(CMsgGCGetIPReputation other)
```

#### Parameters

`other` [CMsgGCGetIPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation.md)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

