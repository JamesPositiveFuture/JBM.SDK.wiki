#### m_nLineNumber - Protected Member Variable of JBM::SourceCodeInfo class

****Declaration****

`SizeType m_nLineNumber;`

****Purpose****

This variable is used to store the line number of the source code file this info represents. It is intended to be set using the \_\_LINE__ built-in macro.

****Type****

JBM::SizeType

It is a platform dependent unsigned integer value (32 bit if on 32 bit builds, 64 bit on 64 bit builds) used to store the line number within the source file.