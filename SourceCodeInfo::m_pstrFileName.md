#### m_pstrFileName - Protected Member Variable of JBM::SourceCodeInfo class

****Declaration****

`const AnsiChar * m_pstrFileName;`

****Purpose****

This variable is used to store a pointer to the file name of the source code file that this info represents. It is designed to be use set with the \_\_FILE__ builtin macro.

****Type****

const JBM::AnsiChar *

It is a pointer to a a null terminated constant data array of JBM::AnsiChar's, or 8 bit character values where the character value '\0' denotes the end of the string, which is the same as integer value 0.