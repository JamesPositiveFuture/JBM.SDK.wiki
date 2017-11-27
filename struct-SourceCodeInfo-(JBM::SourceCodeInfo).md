#### This page describes JBM::SourceCodeInfo structure that is within the JBM namespace of the JBM.SDK.Memory C++ Library.

* Constructors/Destructor
    * Public
        * [[SourceCodeInfo() throw()|SourceCodeInfo()-throw()-Default-Constructor]]
        * [[SourceCodeInfo(const AnsiChar * pstrFunctionName, const AnsiChar * pstrFileName, SizeType nLineNumber) throw()|SourceCodeInfo-Data-Init-Constructor]]
        * [[SourceCodeInfo(const SourceCodeInfo & info) throw()|SourceCodeInfo(const-SourceCodeInfo-ref-info)-throw()-Copy-Constructor]]
        * [[~SourceCodeInfo() throw()|SourceCodeInfo-Destructor]]
* Member Functions
    * Public
        * [[inline const AnsiChar * GetFunctionName() const throw()|const-AnsiChar-*-GetFunctionName()-const-throw()]]
        * [[inline const AnsiChar * GetFileName() const throw()|const-AnsiChar-*-GetFileName()-const-throw()]]
        * [[inline SizeType GetLineNumber() const throw()|SizeType-GetLineNumber()-const-throw()]]
* Overloaded Operators
    * Public
        * [[const SourceCodeInfo & operator= (const SourceCodeInfo & info) throw()|SourceCodeInfo::operator=(const-SourceCodeInfo-reference-info)-throw()]]
        * [[bool operator== (const SourceCodeInfo & info) const throw()|SourceCodeInfo::operator==(const-SourceCodeInfo-reference-info)-const-throw()]]
        * [[bool operator!= (const SourceCodeInfo & info) const throw()|SourceCodeInfo::operator!=(const-SourceCodeInfo-reference-info)-const-throw()]]
* Member Variables
    * Protected
        * [[const AnsiChar * m_pstrFunctionName|SourceCodeInfo::m_pstrFunctionName]]
        * [[const AnsiChar * m_pstrFileName|SourceCodeInfo::m_pstrFileName]]
        * [[SizeType m_nLineNumber|SourceCodeInfo::m_nLineNumber]]