# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse"></a> Class CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse : IMessage<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse>, IEquatable<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse>, IDeepCloneable<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\>, 
[IEquatable<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\>\(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse, params CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse__ctor"></a> CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\(\)

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_"></a> CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\)

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_ResultFieldNumber"></a> ResultFieldNumber

```csharp
public const int ResultFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_HasResult"></a> HasResult

```csharp
public bool HasResult { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_Result"></a> Result

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.Types.EResponse Result { get; set; }
```

#### Property Value

 [CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md).[Types](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.Types.md).[EResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.Types.EResponse.md)

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_ClearResult"></a> ClearResult\(\)

```csharp
public void ClearResult()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_"></a> Equals\(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalDevResetPlayerStatsResponse_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

