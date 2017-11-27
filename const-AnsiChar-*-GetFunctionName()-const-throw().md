#### inline const AnsiChar * GetFunctionName() const throw() - Accessor inline function of struct JBM::SourceCodeInfo

****Purpose****

The purpose of this function is to retrieve the pointer to the null terminator array of characters that represents the function name of the source code file this info represents.

****Return Value****

const AnsiChar *

The return value is a pointer to a constant data array of chars. This is typically referred to a "C" style string, as the array is null terminated with the '\0' character, or 0 integer value, to denote the end of the string.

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

    const AnsiChar * pstrFuncName = myInfo.GetFunctionName();

}`