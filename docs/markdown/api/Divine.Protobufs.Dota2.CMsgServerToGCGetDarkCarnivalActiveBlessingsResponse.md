# <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse"></a> Class CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse

Namespace: [Divine.Protobufs.Dota2](Divine.Protobufs.Dota2.md)  
Assembly: Divine.Protobufs.dll  

```csharp
public sealed class CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse : IMessage<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse>, IEquatable<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse>, IDeepCloneable<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse>, IBufferMessage, IMessage
```

#### Inheritance

[object](https://learn.microsoft.com/dotnet/api/system.object) ← 
[CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse.md)

#### Implements

IMessage<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\>, 
[IEquatable<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\>](https://learn.microsoft.com/dotnet/api/system.iequatable\-1), 
IDeepCloneable<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\>, 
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
[EnumerableExtensions.In<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\>\(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse, params CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\[\]\)](Divine.Extensions.EnumerableExtensions.md\#Divine\_Extensions\_EnumerableExtensions\_In\_\_1\_\_\_0\_\_\_0\_\_\_)

## Constructors

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse__ctor"></a> CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse()
```

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse__ctor_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_"></a> CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\)

```csharp
public CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse.md)

## Fields

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_PlayersFieldNumber"></a> PlayersFieldNumber

```csharp
public const int PlayersFieldNumber = 1
```

#### Field Value

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

## Properties

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_Descriptor"></a> Descriptor

```csharp
public static MessageDescriptor Descriptor { get; }
```

#### Property Value

 MessageDescriptor

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_Parser"></a> Parser

```csharp
public static MessageParser<CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse> Parser { get; }
```

#### Property Value

 MessageParser<[CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse.md)\>

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_Players"></a> Players

```csharp
public RepeatedField<CMsgDarkCarnivalActiveBlessings> Players { get; }
```

#### Property Value

 RepeatedField<[CMsgDarkCarnivalActiveBlessings](Divine.Protobufs.Dota2.CMsgDarkCarnivalActiveBlessings.md)\>

## Methods

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_CalculateSize"></a> CalculateSize\(\)

```csharp
public int CalculateSize()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_Clone"></a> Clone\(\)

```csharp
public CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse Clone()
```

#### Returns

 [CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_Equals_System_Object_"></a> Equals\(object\)

```csharp
public override bool Equals(object other)
```

#### Parameters

`other` [object](https://learn.microsoft.com/dotnet/api/system.object)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_Equals_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_"></a> Equals\(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\)

```csharp
public bool Equals(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse.md)

#### Returns

 [bool](https://learn.microsoft.com/dotnet/api/system.boolean)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_GetHashCode"></a> GetHashCode\(\)

```csharp
public override int GetHashCode()
```

#### Returns

 [int](https://learn.microsoft.com/dotnet/api/system.int32)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_MergeFrom_Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_"></a> MergeFrom\(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse\)

```csharp
public void MergeFrom(CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse other)
```

#### Parameters

`other` [CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse](Divine.Protobufs.Dota2.CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse.md)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_MergeFrom_Google_Protobuf_CodedInputStream_"></a> MergeFrom\(CodedInputStream\)

```csharp
public void MergeFrom(CodedInputStream input)
```

#### Parameters

`input` CodedInputStream

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_ToString"></a> ToString\(\)

```csharp
public override string ToString()
```

#### Returns

 [string](https://learn.microsoft.com/dotnet/api/system.string)

### <a id="Divine_Protobufs_Dota2_CMsgServerToGCGetDarkCarnivalActiveBlessingsResponse_WriteTo_Google_Protobuf_CodedOutputStream_"></a> WriteTo\(CodedOutputStream\)

```csharp
public void WriteTo(CodedOutputStream output)
```

#### Parameters

`output` CodedOutputStream

