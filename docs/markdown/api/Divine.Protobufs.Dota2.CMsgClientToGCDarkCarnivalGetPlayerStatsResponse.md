# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse"></a> Class CMsgClientToGCDarkCarnivalGetPlayerStatsResponse

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalGetPlayerStatsResponse : IMessage<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse>, IEquatable<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse>, IDeepCloneable<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\>, 
[IEquatable<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\>\(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse, params CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse__ctor"></a> CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\(\)

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStatsResponse()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_"></a> CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\)

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStatsResponse(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_CollectedAntiqueIdsFieldNumber"></a> CollectedAntiqueIdsFieldNumber

```csharp
public const int CollectedAntiqueIdsFieldNumber = 4
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_CollectedSouvenirIdsFieldNumber"></a> CollectedSouvenirIdsFieldNumber

```csharp
public const int CollectedSouvenirIdsFieldNumber = 3
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_ResultFieldNumber"></a> ResultFieldNumber

```csharp
public const int ResultFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_StatValuesFieldNumber"></a> StatValuesFieldNumber

```csharp
public const int StatValuesFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_CollectedAntiqueIds"></a> CollectedAntiqueIds

```csharp
public RepeatedField<int> CollectedAntiqueIds { get; }
```

#### Property Value

 RepeatedField<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_CollectedSouvenirIds"></a> CollectedSouvenirIds

```csharp
public RepeatedField<int> CollectedSouvenirIds { get; }
```

#### Property Value

 RepeatedField<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_HasResult"></a> HasResult

```csharp
public bool HasResult { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalGetPlayerStatsResponse> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_Result"></a> Result

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.Types.EResponse Result { get; set; }
```

#### Property Value

 [CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md).[Types](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.Types.md).[EResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.Types.EResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_StatValues"></a> StatValues

```csharp
public RepeatedField<ulong> StatValues { get; }
```

#### Property Value

 RepeatedField<[ulong](https://learn.microsoft.com/dotnet/api/system.uint64)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_ClearResult"></a> ClearResult\(\)

```csharp
public void ClearResult()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalGetPlayerStatsResponse Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_"></a> Equals\(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalGetPlayerStatsResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalGetPlayerStatsResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalGetPlayerStatsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalGetPlayerStatsResponse_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

