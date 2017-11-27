#### This page describes the enum types and their values (enumeration constants) that reside within the JBM.SDK.Memory C++ Library

`       **** This page describes the enum types and their values (enumeration constants) that reside within the JBM.SDK.Memory C++ Library

****enum AllocationType****
* AllocationTypeDefaultValue = 0,
* AllocationTypeGeneral = 1,
* AllocationTypeValue = 2,
* AllocationTypeValueArray = 3,
* AllocationTypeObject = 4,
* AllocationTypeObjectArray = 5,
* AllocationTypeHandle = 6,
* AllocationTypeHandleArray = 7

#### ****Base Type: JBM::UShort16****

****AllocationTypeDefaultValue**** - this is the default value for the type, it is mainly defined to be able to have an initialization value for values of this enum type.

****AllocationTypeGeneral**** - this is the value used for any allocation that does not fit the above allocation types and can be used as a custom value if so desired.

****AllocationTypeValue**** - this is any value type object, be it a built-in type (such as an integer of some sort) or a a POD (plain old data) structure, this tells the allocator it is to be treated as a single value object, therefore no destructor needs to be called.

****AllocationTypeValueArray**** - this value designates a value type array of objects, that is multiple value types in a contiguous memory buffer (known as an array).

****AllocationTypeObject**** - this is any type of object that a destructor is required for, this designates a single object.

****AllocationTypeObjectArray**** - this is any type of object array that is allocated with the allocator, this signifies it is an array of objects that require a destructor call.

****AllocationTypeHandle**** - Reserved for future use: Intended to signify a "handle" to an object type, similar if not exactly the same as a handle in Microsoft C++/CLI definition.

****AllocationTypeHandleArray**** - Reserved for future use: Intended to signify a "handle array" of an object type, similar if not exactly the same as a handle in Microsoft C++/CLI definition.