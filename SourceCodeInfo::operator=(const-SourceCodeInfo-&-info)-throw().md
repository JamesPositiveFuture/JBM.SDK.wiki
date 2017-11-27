#### operator= (const SourceCodeInfo \& info) throw() - Assignment operator of struct JBM::SourceCodeInfo

####Purpose####

The purpose of this operator is to assign the value/s (the member variables of the object of this type) of one object to the other object.

****Example Syntax****

`void TestFunction()

{

    // Declare an object of SourceCodeInfo

    JBM::SourceCodeInfo myInfo(__FUNCTION__, __FILE__, __LINE__); // Use the constructor that initializes the variables

    // Declare another object of SourceCodeInfo, but use the default constructor

    JBM::SourceCodeInfo myInfo2;


    // ... Do some other code here

    / ...


    // Call the assignment operator of SourceCodeInfo to assign myInfo2 to myInfo


    myInfo = myInfo2;

}`