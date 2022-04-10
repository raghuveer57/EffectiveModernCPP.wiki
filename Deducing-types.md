# Template Type deduction

### Case 1: 
Param type is a reference or a pointer but not a universal reference
-   If `expr` type is `ref` then ignore the ref part while determining `T`.
-   Then pattern match `expr's` type against `ParamType` to determine `T`

### Case 2: 
Param type is a universal reference
- If `expr` is `lvalue`, then both `T` and `ParamType` are deduced to be `lvalue references`. This is the only case where `T` is deduced to be a `ref`.
- If expr is `rvalue`, the normal case 1 rules apply.

### Case 3: 
Param type is neither a reference nor a pointer
-  parameter is passed into the function by value
- reference, const and volatile all are ignored.

### Array Arguments
- Array decays into a pointer when passed in to a function by *value* or function taking a *pointer* param( `funValue()` or `funPointer()`) 
- The actual type is only deduced when the array is passed into a function taking a reference param( i.e., `funReference()`)
- The same is applicable for functions as well.

### Things to remember
- During template type deduction, arguments that are references are treated as non-references, i.e., their reference-ness is ignored.
- When deducing types for universal reference parameters, lvalue arguments get special treatment.
- When deducing types for by-value parameters, const and/or volatile arguments are treated as non-const and non-volatile.
- During template type deduction, arguments that are array or function names decay to pointers, unless they’re used to initialize references.

# Deducing Auto

Auto type deduction is same as template type deduction with just one exception.
The braced initializer , i.e., { 1, 2, 3} is deduced as `std::initializer_list<T>`

All the three cases which we follow for template type deduction are used here as well
- Case 1 : type specifier is a pointer or a reference, but not a universal reference
- Case 2 : type specifier is universal reference 
- Case 3 : type specifier is neither a pointer nor a reference

If the braced initializer has different data types then the type can't be deduced and the resulting code results in an error.
```
auto var = {1, 3, 5.0}; // error . can't deduce the type
```
Also if a braced initializer is passed into our usual template functions, it throws an `error: type can't be deduced`
If we were to pass a braced initializer to a function, we have to do something like this 
```
template <typename T>
void funInitializerList(std::initializer_list<T> param)
{
    ...
}
```
From C++14 onwards, the return type of a function can be auto. 
Also lamdas may use auto params.
However, it uses template type deduction instead of auto type deduction.
Meaning the below code snippets won't compile
```
auto someFunction()
{
    return {1,2,3}; //error: can't deduce type
}
```
```
vector<int> v;
auto resetV = [&v](const auto& newValue){ v = newValue;};
resetV({1,2,3});
```
### Things to remember
- auto type deduction is usually the same as template type deduction, but auto type deduction assumes that a braced initializer represents a std::initializer_list, and template type deduction doesn’t.
- auto in a function return type or a lambda parameter implies template type deduction, not auto type deduction.( these are allowed from C++14 onwards )

# Understanding decltype
Given a name or an expression, decltype tells you the name's or expression's type.
The results are fairly obvious with few exceptions.
Example: If we have a boolean vector, when the elements are accessed with `[]` operator, it returns a reference to a new object instead of a boolean reference.

Suppose if we are writing a template function that takes a container and an index, and returns the container element at index type after performing authentication, below are the following things to be considered when writing such a function
- functions returning auto type employ template type deduction, i.e., if we are returning a reference, the reference-ness is ignored.
- If we want the function to return the same type as the return expression, use `decltype(auto)` as the return type.
- Use `Universal Reference` to bind lvalue and rvalue parameters.And use `std::forward<T>()` to return.

```
template<typename Container, typename Index>
decltype(auto) authAccess( Container&& c, Index i)
{
   authenticateUser();
   return std::forward<Container>(c)[i];
}
```
### Special Cases
Putting parentheses around a name can change the decltype.
Consider the following code snippet
```
int x = 0;
decltype(x) // is int 
decltype((x)) // is &int
```

### Things to remember
- decltype almost always yields the type of a variable or expression without any modifications.
- For lvalue expressions of type T other than names, decltype always reports a type of T&.
- C++14 supports decltype(auto), which, like auto, deduces a type from its initializer, but it performs the type deduction using the decltype rules.