### JBM::IObject interface - this file describes the JBM::IObject interface

****Purpose****

The purpose of the IObject interface is to define a base object interface for all other interfaces and most (if not all) classes that implement polymorphic behavior (uses/implements virtual functions). It provides one interface method as of right now, but it could be expanded upon in the future.

****Interface Methods****
* Public
    * virtual void DeleteThisObject() throw() = 0; // (abstract)

DeleteThisObject interface method is designed so that any client of any interface can delete the object regardless of who allocated it, and allows someone to define static operator new/delete for their class type, implement IObject, and call your own version of delete within DeleteThisObject() implementation, and it's guaranteed the correct version will be called.

***Example***

`        class MyClass : public IObject
     {
     public:
          MyClass() throw()
          {
          }

          virtual ~MyClass() throw()
          {
          }

          // IObject
          virtual void DeleteThisObject() throw()
          {
              delete this;
          }

          static void * operator new(size_t nSize) throw()
          {
              return some_allocation_function(nSize);
          }

          static void operator delete(void * lpBuffer) throw()
          {
              some_deallocation_function(lpBuffer);
          }
     };
`