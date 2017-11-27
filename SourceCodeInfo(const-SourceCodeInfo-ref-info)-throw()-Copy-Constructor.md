#### SourceCodeInfo(const SourceCodeInfo \& info) throw() - Copy constructor of the JBM::SourceCodeInfo structure.

****Purpose****

The purpose of this function is to construct the JBM::SourceCodeInfo object, copying the value/s from another JBM::SourceCodeInfo object.

****Return Value****

There is no return value for this function.

****Calling Convention****

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

A constant data reference to a JBM::SourceCodeInfo object, it "could" point at an object of a derived class of JBM::SourceCodeInfo as well. SourceCodeInfo is not a 'sealed' class, but it DOES NOT have a virtual destructor.

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

`void TestFunction()

{

    JBM::SourceCodeInfo myInfo(__FUNCTION__, "MySourceFileName.cpp", __LINE__);

    // or

    JBM::SourceCodeInfo myInfo2(myInfo); // Official way

    JBM::SourceCodeInfo myInfo3 = myInfo; // this looks like an assignment operator call, but if it is when
                                          // the object is declared, the initialization calls the copy constructor
}`