## Reading Material

* [Wikipedia](https://en.wikipedia.org/wiki/Concepts_(C%2B%2B)) on Concepts (a good start)
* [Good Concepts](http://www.stroustrup.com/good_concepts.pdf) by the inventor of C++ on why concepts are one of the best things since C++ (must read!)
* [Current draft for Standard](http://open-std.org/JTC1/SC22/WG21/docs/papers/2016/n4630.pdf) (if you are interested in the details)


## Code example and tasks

In the following we will specialize the operation of doubling a number. In the general case we will want to use multiplication by two, but for integral types we want to use bit shifting.
We also want to check how programming errors are shown to the user, because it is an important indicator of how easy a solution is (in addition to code complexity).

### via inheritance

<details><summary>Code (click to expand)</summary><p>
```c++
#include <iostream>
#include <type_traits>

class Number
{
public:
    double val;
    Number() {}
    Number(double in) : val{in} {}
    virtual Number doubleTheValue() const
    {
        std::cerr << "general funcion!\n";
        return val * 2;
    }

    operator double() const
    {
        return val;
    }

};

class DoubleNumber : public Number
{
public:
    DoubleNumber(double in) : Number(in) {}
};

class IntNumber : public Number
{
public:
    int val;
    IntNumber(int in) : val{in} {}
    virtual Number doubleTheValue() const
    {
        std::cerr << "special funcion!\n";
        return (val << 1);
    }
    operator int() const
    {
        return val;
    }
};

void print2(Number const & v)
{
    std::cout << v.doubleTheValue() << '\n';
}

int main()
{
//    print2("foo");
    print2(DoubleNumber{0.2});
    print2(IntNumber{2});

    return 0;
}
```
</details>

**Pro**:
* it works
* if we uncomment `print2("foo");` we immediately get a readable error in the definition of `print2`:
```
doubleTheValue_object.cpp: In function 'int main()':
doubleTheValue_object.cpp:52:17: error: invalid initialization of reference of type 'const Number&' from expression of type 'const char [4]'
     print2("foo");
                 ^
doubleTheValue_object.cpp:45:6: note: in passing argument 1 of 'void print2(const Number&)'
 void print2(Number const & v)
      ^~~~~~
```
**Con**:
* the default case is actually already a specialization (in this case double)
* boilerplate constructors
* the polymorphism is **runtime** polymorphism so its slower


