#### SourceCodeInfo(const AnsiChar * pstrFunctionName, const AnsiChar * pstrFileName, SizeType nLineNumber) throw() - Data initialization constructor of the JBM::SourceCodeInfo structure.

****Purpose****

The purpose of this function is to construct the JBM::SourceCodeInfo object to the specified data values,

****Return Value****

There is no return value for this function.

****Calling Convention****

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

const AnsiChar * pstrFunctionName

A pointer to the null terminated char array (which means the last character in the array is the '\0' character, or 0 integer value - which signals the end of the 'string') which represents the function name of the source code file this object represents.

const AnsiChar * pstrFileName

A pointer to the null terminated char array which represents the source file name of the source code file this object represents.

SizeType nLineNumber

The platform dependendent (size wise) unsigned integer value that represents the line number of the source code file this object represents. 32-bit on 32-bit platform, 64-bit on 64-bit platform.

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

`void TestFunction()

{

    JBM::SourceCodeInfo myObj("TestFunction()", __FILE__, __LINE__);

}`