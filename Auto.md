# Prefer auto to explicit type declarations

* Using auto ensures that the declared variable is always initialised.
* Using auto when representing complex types like `the value pointed by an iterator` or `a closure(where the type is known only to compilers) `. For example: function objects can be used to represent lambda closures
```
   std::function<bool(const std::unique_ptr<Widget>&,
                      const std::unique_ptr<Widget>&)>
     derefUPLess = [](const std::unique_ptr<Widget>& p1,
                      const std::unique_ptr<Widget>& p2)
                     { return *p1 < *p2; };
```
> It is important to understand that using function object here is not as same as using auto. `auto = type of the closure` or `function object = instantiation of std::function()` which uses more memory and is certain to be slower than auto.
* Using auto avoids the problems related to `type shortcuts`. Consider the below code snippet for getting the size of the vector
```
   std::vector<int> v;
   unsigned sz = v.size();
   auto sz = v.size() // so's type is std::vector<int>::size_type
``` 
> The actual return type for size() is `std::vector<int>::size_type` and using unsigned in this case is incorrect when on 64 bit machines