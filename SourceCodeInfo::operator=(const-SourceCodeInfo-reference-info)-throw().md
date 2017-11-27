#### operator= (const SourceCodeInfo \& info) throw() - Assignment operator of struct JBM::SourceCodeInfo

****Purpose****

The purpose of this operator is to assign the value/s (the member variables of the object of this type) of one object to the other object.

****Return Value****

const JBM::SourceCodeInfo &

The return value is a constant reference to the object that called the assignment operator (that is the left hand side object, the invoker by the '.' member selection operator if on a reference or the object directly, or through the '->' member selection operator through a pointer).

****Calling Convention****

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

const JBM::SourceCodeInfo & info

This argument is a reference to the SourceCodeInfo object that you wish to assign to the object.

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

`void TestFunction()

{

    // Declare an object of SourceCodeInfo

    JBM::SourceCodeInfo myInfo(__FUNCTION__, __FILE__, __LINE__); // Use the constructor that initializes the variables

    // Declare another object of SourceCodeInfo, but use the default constructor

    JBM::SourceCodeInfo myInfo2;


    // ... Do some other code here


    // Call the assignment operator of SourceCodeInfo to assign myInfo to myInfo2


    ****myInfo2 = myInfo;****

}`