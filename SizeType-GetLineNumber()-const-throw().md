#### inline SizeType GetLineNumber() const throw() - Accessor inline function of struct JBM::SourceCodeInfo

****Purpose****

The purpose of this function is to retrieve the unsigned integer value that represents the line number of the source code file this info represents.

****Return Value****

SizeType

The return value is a platform dependent unsigned integer, 32-bits if on 32-bit platform, 64-bits on 64-bit platform.

****Calling Convention****

NOTE: This function is inline, therefore this should not be a factor, however... Exporting the class from the *.dll does in fact create an exported "out of line" version of this function.

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

There are no "explicit" arguments to this function, only requirement is that an object of type JBM::SourceCodeInfo call this function. (or through a function pointer with that object)

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

`void TestFunction()

{

    JBM::SourceCodeInfo myInf0(__FUNCTION__, __FILE__, __LINE__);

    const SizeType nConstantLineNumber = myInfo.GetLineNumber();

    SizeType nVolatileLineNumber = myInfo.GetLineNumber();

}`