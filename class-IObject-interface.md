### JBM::IObject interface - this file describes the JBM::IObject interface

****Purpose****

The purpose of the IObject interface is to define a base object interface for all other interfaces and most (if not all) classes that implement polymorphic behavior (uses/implements virtual functions). It provides one interface method as of right now, but it could be expanded upon in the future.

****Interface Methods****
* Public
    * virtual void DeleteThisObject() throw() = 0; // (abstract)

DeleteThisObject interface method is designed so that any client of any interface can delete the object regardless of who allocated it, and allows someone to define static operator new/delete for their class type, implement IObject, and call your own version of delete within DeleteThisObject() implementation, and it's guaranteed the correct version will be called.

****Example****

     // Declaration, preferably in a header file (.h, .hpp)
     #ifndef __MYCLASS_HPP__
     #define __MYCLASS_HPP__

     class MyClass : public IObject
     {
     public:
          MyClass() throw();

          virtual ~MyClass() throw();

          // IObject
          virtual void DeleteThisObject() throw();

          static void * operator new(size_t nSize) throw();
          static void operator delete(void * lpBuffer) throw();
     };

     #endif


The implementation would be below, below would be MyClass.cpp

`
      '#include \"MyClass.hpp\"'

     MyClass::MyClass() throw()
     {
     }

     MyClass::~MyClass() throw()
     {
     }

     void MyClass::DeleteThisObject() throw()
     {
         delete this;
     }

     void * MyClass::operator new(size_t nSize) throw()
     {
         return some_allocation_function(nSize);
     }

     void MyClass::operator delete(void * lpObject) throw()
     {
          some_deallocation_function(lpObject);
     }