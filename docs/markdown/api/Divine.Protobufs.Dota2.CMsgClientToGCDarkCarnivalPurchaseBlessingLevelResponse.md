# <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse"></a> Class CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse : IMessage<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse>, IEquatable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse>, IDeepCloneable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md)

#### Implements

IMessage<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\>, 
[IEquatable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\>, 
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
[EnumerableExtensions.In<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\>\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse, params CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse__ctor"></a> CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\(\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse__ctor_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_"></a> CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_BlessingLevelFieldNumber"></a> BlessingLevelFieldNumber

```csharp
public const int BlessingLevelFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_ResultFieldNumber"></a> ResultFieldNumber

```csharp
public const int ResultFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_BlessingLevel"></a> BlessingLevel

```csharp
public uint BlessingLevel { get; set; }
```

#### Property Value

 [uint](https://learn.microsoft.com/dotnet/api/system.uint32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_HasBlessingLevel"></a> HasBlessingLevel

```csharp
public bool HasBlessingLevel { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_HasResult"></a> HasResult

```csharp
public bool HasResult { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_Parser"></a> Parser

```csharp
public static MessageParser<CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_Result"></a> Result

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.Types.EResponse Result { get; set; }
```

#### Property Value

 [CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md).[Types](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.Types.md).[EResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.Types.EResponse.md)

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_ClearBlessingLevel"></a> ClearBlessingLevel\(\)

```csharp
public void ClearBlessingLevel()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_ClearResult"></a> ClearResult\(\)

```csharp
public void ClearResult()
```

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_Clone"></a> Clone\(\)

```csharp
public CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse Clone()
```

#### Returns

 [CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_Equals_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_"></a> Equals\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\)

```csharp
public bool Equals(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_MergeFrom_Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_"></a> MergeFrom\(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse\)

```csharp
public void MergeFrom(CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse other)
```

#### Parameters

`other` [CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse](Divine.Protobufs.Dota2.CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgClientToGCDarkCarnivalPurchaseBlessingLevelResponse_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

