# <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse"></a> Class CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse : IMessage<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse>, IEquatable<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse>, IDeepCloneable<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md)

#### Implements

IMessage<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\>, 
[IEquatable<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\>, 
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
[EnumerableExtensions.In<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\>\(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse, params CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse__ctor"></a> CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse()
```

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse__ctor_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_"></a> CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\)

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_HeroIdsFieldNumber"></a> HeroIdsFieldNumber

```csharp
public const int HeroIdsFieldNumber = 2
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_ResultFieldNumber"></a> ResultFieldNumber

```csharp
public const int ResultFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_HasResult"></a> HasResult

```csharp
public bool HasResult { get; }
```

#### Property Value

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_HeroIds"></a> HeroIds

```csharp
public RepeatedField<int> HeroIds { get; }
```

#### Property Value

 RepeatedField<[int](https://learn.microsoft.com/dotnet/api/system.int32)\>

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_Parser"></a> Parser

```csharp
public static MessageParser<CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_Result"></a> Result

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.Types.EResponse Result { get; set; }
```

#### Property Value

 [CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md).[Types](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.Types.md).[EResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.Types.EResponse.md)

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_ClearResult"></a> ClearResult\(\)

```csharp
public void ClearResult()
```

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_Clone"></a> Clone\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse Clone()
```

#### Returns

 [CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_Equals_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_"></a> Equals\(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\)

```csharp
public bool Equals(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_MergeFrom_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_"></a> MergeFrom\(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse\)

```csharp
public void MergeFrom(CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalHeroUnlocksResponse_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

