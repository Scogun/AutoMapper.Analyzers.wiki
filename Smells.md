Here are all smells
### AMA0001
Profile doesn't contain maps

Profile class must contain maps.

Example:
```csharp
    public class TestProfile : Profile
    {
    }
```
Fix:
Fix is in progress.
### AMA0002
Identical names properties are manual mapped

Properties with identical names should not be mapped manually.

Example:
```csharp
    public class TestProfile : Profile
    {
        CreateMap<InputObject, OutputObject>()
            .ForMember(dest => dest.Id, opt => opt.MapFrom(src => src.Id));
    }
```
Fix:
```csharp
    public class TestProfile : Profile
    {
        CreateMap<InputObject, OutputObject>();
    }
```
### AMA0003
Manual checkind thar src is not null
### AMA0004
ForMember ignore for all left properties
### AMA0005
Manual flattening of complex model
### AMA0006
Manual flattening of naming similar complex model
### AMA0007
Useless try-catch/finally covering of CreateMap calls