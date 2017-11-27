#### SourceCodeInfo() throw() - Default constructor of the JBM::SourceCodeInfo structure.

****Purpose****

The purpose of this function is to construct the JBM::SourceCodeInfo object to it's default value/s.

****Return Value****

There is no return value for this function.

****Calling Convention****

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

There are no "explicit" arguments to this function, only requirement is that an object of type JBM::SourceCodeInfo call this function. (or through a function pointer with that object)

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

`void TestFunction()

{

    JBM::SourceCodeInfo myInfo;

    // or

    JBM::SourceCodeInfo myInfo2();

}`