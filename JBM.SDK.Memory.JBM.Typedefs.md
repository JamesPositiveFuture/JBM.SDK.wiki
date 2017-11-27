#### This page describes the typedef's that are defined within the JBM namespace of the JBM.SDK.Mempory Software Development Kit.

`typedef char AnsiChar, Int8;`

AnsiChar is the typename used for referencing all 8 bit 'character' values. That is when the value is to be thought of as a 'character' and not a signed 8-bit integer, AnsiChar is the typename used.

Int8 will be used in reference when the type is to be thought of as a signed 8 bit integer value.

`typedef wchar_t UniChar, UnicodeChar;`

UniChar is the typename used for referencing all 16 bit 'character' values, that is UNICODE text characters. It represents the wchar_t built-in type.

`typedef unsigned char Byte, UInt8`

Byte is the typename used for general purpose use of the built-in unsigned char type. Almost anywhere/everywhere except when the value is to be thought of as an unsigned 8 bit integer (that means's it's actual integer value is being formatted, something similar) then it is treated as the Byte typename.

`typedef short Short16, Int16, Short;`

This is pretty much self explanatory. There is no secret as to what this typedef statement is for, it simply states that the signed 16 bit integer type short is to be referenced as the above typenames.

`typedef unsigned short UShort16, UShort, UInt16;`

Explains itself, typedef'd the unsigned 16 bit integer type, unsigned short to the above typenames.

`typedef long Long32, Long, Int32;`

The 32-bit signed integer typedef's, I am more partial to the unsigned variety, but that's okay.

`typedef unsigned long ULong32, ULong, UInt32;`

My favorite value when it comes to built in types! These are the typedef's for the unsigned 32 bit integer type (unsigned long) in the JBM SDK's.

`typedef long long Long64, LongLong, Int64;`

JBM standard typedef for the signed 64 bit integer type.

`typedef unsigned long long ULong64, ULongLong, UInt64;`

Unsigned variety of the 64 bit type definition.

`typedef int Integer, Integer32;`

`typedef unsigned int UInteger, UInteger32;`

Typedef's for the int and unsigned int built-in types.

`typedef float FPValue32, Float32, Float;`

`typedef double FPValue64, Double64, Double;`

Typedef's for the single (32 bit) and double (64 bit) precision floating point values.

#### Platform specific typedefs (32-bit versus 64-bit)

`#if defined(JBM_SDK_PLATFORM_32BITS)`

    `typedef UInteger SizeType;`
    `typedef Integer SignedSizeType;`

`#elif defined(JBM_SDK_PLATFORM_64BITS)`

    `typedef ULong64 SizeType;`
    `typedef Long64 SignedSizeType;`

`#endif`

#### Function Pointer Typedef's

`typedef void (JBM_SDK_CALL * PFN_DestructorStubFunction)(void * lpObject, SizeType nObjectCount);`

This is the the function pointer definition for the destructor stub function designed to work with the the allocators in order to be able to delete objects and object arrays without having to know themselves the exact type.

****Calling Convention****

JBM_SDK_CALL - This is platform dependent, but is defined to be __stdcall on 32 bit Windows, and __fastcall on 64 bit Windows.

****Parameters:****

    void * lpObject - Pointer to the object, or the base of the array (which is the first object) in the case of multiple objects (array data)
    SizeType nObjectCount - the amount of objects that must be "destroyed", that is how many objects to call the destructor on.