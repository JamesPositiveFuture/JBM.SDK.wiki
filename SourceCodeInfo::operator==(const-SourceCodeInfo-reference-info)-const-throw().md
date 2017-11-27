#### operator== (const SourceCodeInfo \& info) throw() - comparison operator of struct JBM::SourceCodeInfo

****Purpose****

The purpose of this operator is to compare the values of two JBM::SourceCodeInfo objects and determine if the objects' are equal.

****Return Value****

bool

The return value is a built-in bool type, where the value is either true or false. The 'true' value signifies the objects were equal, 'false' means that they are not equal.

****Calling Convention****

There is no specific defined calling convention for this operator, it is defined to be the default of the compiler, which is __thiscall on 32-bit Windows and __fastcall on 64-bit Windows.

****Arguments****

const JBM::SourceCodeInfo & info

This argument is a reference to the SourceCodeInfo object that you wish to compare to.

****Exceptions****

This function does not throw exceptions.


****Example Syntax****

`void TestFunction()

{

    // Declare an object of SourceCodeInfo

    JBM::SourceCodeInfo myInfo(__FUNCTION__, __FILE__, __LINE__); // Use the constructor that initializes the variables


   // declare 2 more objects of SourceCodeInfo

   JBM::SourceCodeInfo myInfo2(myInfo), myInfo3;

   myInfo3.SetLineNumber(512);

   // compare myInfo and myInfo2, they should be equal


   if (myInfo == myInfo2)

   {

       // Display some info here

   }

   // compare myInfo2 and myInfo3, compare versus false so the code will execute

   if ( (myInfo == myInfo2) == false)
   {
       // display some other info here
   }

}`