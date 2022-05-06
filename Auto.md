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
* Another example is with unordered map
```
std::unordered_map<std::string, int> m;
for( const std::pair<std::string, int>& p : m)
{
  //do something with p
}
```
> The above code looks alright, but the underlying type for the pair should be <const std::string, int> since the key is constant. And when we use the above syntax, temporary objects are created/destroyed to match with the declared type, thus resulting in a performance hit. These kind of situations can be easily autoed away.
* Refactoring becomes easier when we use auto, since the function calls need not be replaced when changing the return types.

## Things to remember
* auto variables must be initialised, are generally immune to type mismatches that can lead to portability or efficiency problems, can ease the process of refactoring, and typically require less typing than variables with explicitly specified types.
* auto-typed variables are subject to the pitfalls described in items 2 and 6 ( i.e. std::initializer_list and boolean vector<bool>[])

# Use the explicitly typed initializer when auto deduces undesired types ( Item 6)