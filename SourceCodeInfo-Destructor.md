#### ~SourceCodeInfo() throw() - Destructor of the JBM::SourceCodeInfo structure.

****Purpose****

The purpose of this function (as with all object types) is to "destroy:" the object. A better term for this would be to use this opportunity to free any memory/close resources such as files/etc... that are not referenced by another 'owning' object.

****Return Value****

There is no return value for this function.

****Calling Convention****

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

There are no "explicit" arguments to this function, only requirement is that an object of type JBM::SourceCodeInfo call this function. (or through a function pointer with that object)

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

NOTE: Generally, you are encouraged not to call the destructor explicitly, you can in fact do this, but it is not recommended unless you know exactly what you are doing, because an object on the stack (an auto variable) will have it's destructor called when it goes out of scope, that is when the function returns or an exception is thrown. This will only occur with stack objects and not heap objects, those allocated via some dynamic means, by default anyways.. (There's a solution in this library, wait for JBM::CAllocator documentation)

`void TestFunction()

{

    // If you want to call the destructor explicitly, you are encouraged to use the inline placement new on a buffer yourself, such as the below

    // DO NOT MAKE A HABIT OF THIS, BUT IT WORKS
    const SizeType nObjectSize = sizeof(JBM::SourceCodeInfo);

    unsigned char ucBufferData[nObjectSize];
    void * pBufferAddress = &ucBufferData[0];

    // placement new operator, calls constructor and constructs the object at pBufferAddress

    JBM::SourceCodeInfo * pInfo = new (pBufferAddress) JBM::SourceCodeInfo(__FUNCTION__, __FILE__, __LINE__);

    // What to do to invoke destructor? That's simple

    pInfo->~SourceCodeInfo();

}`