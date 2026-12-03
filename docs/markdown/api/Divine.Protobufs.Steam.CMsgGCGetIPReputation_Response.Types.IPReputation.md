# <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation"></a> Class CMsgGCGetIPReputation\_Response.Types.IPReputation

Namespace: [Divine.Protobufs.Steam](Divine.Protobufs.Steam.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgGCGetIPReputation_Response.Types.IPReputation : IMessage<CMsgGCGetIPReputation_Response.Types.IPReputation>, IEquatable<CMsgGCGetIPReputation_Response.Types.IPReputation>, IDeepCloneable<CMsgGCGetIPReputation_Response.Types.IPReputation>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgGCGetIPReputation\_Response.Types.IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)

#### Implements

IMessage<CMsgGCGetIPReputation\_Response.Types.IPReputation\>, 
[IEquatable<CMsgGCGetIPReputation\_Response.Types.IPReputation\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgGCGetIPReputation\_Response.Types.IPReputation\>, 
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
[EnumerableExtensions.In<CMsgGCGetIPReputation\_Response.Types.IPReputation\>\(CMsgGCGetIPReputation\_Response.Types.IPReputation, params CMsgGCGetIPReputation\_Response.Types.IPReputation\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation__ctor"></a> IPReputation\(\)

```csharp
public IPReputation()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation__ctor_Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_"></a> IPReputation\(IPReputation\)

```csharp
public IPReputation(CMsgGCGetIPReputation_Response.Types.IPReputation other)
```

#### Parameters

`other` [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md).[Types](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.md).[IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)

## Fields

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_AsnFieldNumber"></a> AsnFieldNumber

```csharp
public const int AsnFieldNumber = 5
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_AsnSuspicionScoreFieldNumber"></a> AsnSuspicionScoreFieldNumber

```csharp
public const int AsnSuspicionScoreFieldNumber = 6
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IpFieldNumber"></a> IpFieldNumber

```csharp
public const int IpFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IpSuspicionScoreFieldNumber"></a> IpSuspicionScoreFieldNumber

```csharp
public const int IpSuspicionScoreFieldNumber = 3
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IsAsnSuspiciousFieldNumber"></a> IsAsnSuspiciousFieldNumber

```csharp
public const int IsAsnSuspiciousFieldNumber = 7
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IsIpSuspiciousFieldNumber"></a> IsIpSuspiciousFieldNumber

```csharp
public const int IsIpSuspiciousFieldNumber = 4
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_SuccessFieldNumber"></a> SuccessFieldNumber

```csharp
public const int SuccessFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Asn"></a> Asn

```csharp
public uint Asn { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_AsnSuspicionScore"></a> AsnSuspicionScore

```csharp
public float AsnSuspicionScore { get; set; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasAsn"></a> HasAsn

```csharp
public bool HasAsn { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasAsnSuspicionScore"></a> HasAsnSuspicionScore

```csharp
public bool HasAsnSuspicionScore { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasIp"></a> HasIp

```csharp
public bool HasIp { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasIpSuspicionScore"></a> HasIpSuspicionScore

```csharp
public bool HasIpSuspicionScore { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasIsAsnSuspicious"></a> HasIsAsnSuspicious

```csharp
public bool HasIsAsnSuspicious { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasIsIpSuspicious"></a> HasIsIpSuspicious

```csharp
public bool HasIsIpSuspicious { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_HasSuccess"></a> HasSuccess

```csharp
public bool HasSuccess { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Ip"></a> Ip

```csharp
public uint Ip { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IpSuspicionScore"></a> IpSuspicionScore

```csharp
public float IpSuspicionScore { get; set; }
```

#### Property Value

 [float](https://learn.microsoft.com/dotnet/api/system.single)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IsAsnSuspicious"></a> IsAsnSuspicious

```csharp
public bool IsAsnSuspicious { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_IsIpSuspicious"></a> IsIpSuspicious

```csharp
public bool IsIpSuspicious { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Parser"></a> Parser

```csharp
public static MessageParser<CMsgGCGetIPReputation_Response.Types.IPReputation> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md).[Types](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.md).[IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)\>

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Success"></a> Success

```csharp
public bool Success { get; set; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

## Methods

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearAsn"></a> ClearAsn\(\)

```csharp
public void ClearAsn()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearAsnSuspicionScore"></a> ClearAsnSuspicionScore\(\)

```csharp
public void ClearAsnSuspicionScore()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearIp"></a> ClearIp\(\)

```csharp
public void ClearIp()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearIpSuspicionScore"></a> ClearIpSuspicionScore\(\)

```csharp
public void ClearIpSuspicionScore()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearIsAsnSuspicious"></a> ClearIsAsnSuspicious\(\)

```csharp
public void ClearIsAsnSuspicious()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearIsIpSuspicious"></a> ClearIsIpSuspicious\(\)

```csharp
public void ClearIsIpSuspicious()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ClearSuccess"></a> ClearSuccess\(\)

```csharp
public void ClearSuccess()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Clone"></a> Clone\(\)

```csharp
public CMsgGCGetIPReputation_Response.Types.IPReputation Clone()
```

#### Returns

 [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md).[Types](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.md).[IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_Equals_Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_"></a> Equals\(IPReputation\)

```csharp
public bool Equals(CMsgGCGetIPReputation_Response.Types.IPReputation other)
```

#### Parameters

`other` [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md).[Types](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.md).[IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_MergeFrom_Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_"></a> MergeFrom\(IPReputation\)

```csharp
public void MergeFrom(CMsgGCGetIPReputation_Response.Types.IPReputation other)
```

#### Parameters

`other` [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md).[Types](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.md).[IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Types_IPReputation_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

