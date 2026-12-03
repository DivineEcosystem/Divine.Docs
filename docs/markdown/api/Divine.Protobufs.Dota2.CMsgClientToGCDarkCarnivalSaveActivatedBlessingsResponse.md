# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse"></a> Class CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse : IMessage<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse>, IEquatable<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse>, IDeepCloneable<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\>, 
[IEquatable<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\>\(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse, params CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse__ctor"></a> CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\(\)

```csharp
public CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_"></a> CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\)

```csharp
public CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_ResultFieldNumber"></a> ResultFieldNumber

```csharp
public const int ResultFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_HasResult"></a> HasResult

```csharp
public bool HasResult { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_Result"></a> Result

```csharp
public CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.Types.EResponse Result { get; set; }
```

#### Property Value

 [CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md).[Types](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.Types.md).[EResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.Types.EResponse.md)

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_ClearResult"></a> ClearResult\(\)

```csharp
public void ClearResult()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_"></a> Equals\(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalSaveActivatedBlessingsResponse_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

