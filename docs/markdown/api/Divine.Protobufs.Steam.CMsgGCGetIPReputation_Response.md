# <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response"></a> Class CMsgGCGetIPReputation\_Response

Namespace: [Divine.Protobufs.Steam](Divine.Protobufs.Steam.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgGCGetIPReputation_Response : IMessage<CMsgGCGetIPReputation_Response>, IEquatable<CMsgGCGetIPReputation_Response>, IDeepCloneable<CMsgGCGetIPReputation_Response>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md)

#### Implements

IMessage<CMsgGCGetIPReputation\_Response\>, 
[IEquatable<CMsgGCGetIPReputation\_Response\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgGCGetIPReputation\_Response\>, 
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
[EnumerableExtensions.In<CMsgGCGetIPReputation\_Response\>\(CMsgGCGetIPReputation\_Response, params CMsgGCGetIPReputation\_Response\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response__ctor"></a> CMsgGCGetIPReputation\_Response\(\)

```csharp
public CMsgGCGetIPReputation_Response()
```

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response__ctor_Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_"></a> CMsgGCGetIPReputation\_Response\(CMsgGCGetIPReputation\_Response\)

```csharp
public CMsgGCGetIPReputation_Response(CMsgGCGetIPReputation_Response other)
```

#### Parameters

`other` [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md)

## Fields

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_ReputationsFieldNumber"></a> ReputationsFieldNumber

```csharp
public const int ReputationsFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Parser"></a> Parser

```csharp
public static MessageParser<CMsgGCGetIPReputation_Response> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md)\>

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Reputations"></a> Reputations

```csharp
public RepeatedField<CMsgGCGetIPReputation_Response.Types.IPReputation> Reputations { get; }
```

#### Property Value

 RepeatedField<[CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md).[Types](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.md).[IPReputation](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.Types.IPReputation.md)\>

## Methods

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Clone"></a> Clone\(\)

```csharp
public CMsgGCGetIPReputation_Response Clone()
```

#### Returns

 [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_Equals_Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_"></a> Equals\(CMsgGCGetIPReputation\_Response\)

```csharp
public bool Equals(CMsgGCGetIPReputation_Response other)
```

#### Parameters

`other` [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_MergeFrom_Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_"></a> MergeFrom\(CMsgGCGetIPReputation\_Response\)

```csharp
public void MergeFrom(CMsgGCGetIPReputation_Response other)
```

#### Parameters

`other` [CMsgGCGetIPReputation\_Response](Divine.Protobufs.Steam.CMsgGCGetIPReputation\_Response.md)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Steam_CMsgGCGetIPReputation_Response_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

