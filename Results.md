# Description
Embedding languages involves integrating one programming language within another to take advantage of the strengths and features of both. This technique allows a host language to include and execute code written in another (embedded) language. The embedded language typically handles specific tasks that are more efficiently managed or expressed within its syntax and capabilities.

One of the most common programming language that is embedded into other programming languages is Lua, because it is self-contained and small in size. It also offers simple and easy to understand syntax.

One of the key notes of embedding languages is the performance. Specifically how much time it takes for the embedded language to interopt with the host programming language and how much memory is used in the process. This report explores and discusses the speed of interoperability between Lua and C++ (as the host programming language).

The prototype uses the latest lua54.dll library from [lua.org](https://lua.org/). The base code can be found [here](https://github.com/ardaboyroo/CMGT_EmbeddingLanguages/blob/main/LuaEmbedding.cpp).

**Evaluation Proposal:**

Embed Lua into C++ and benchmark the interoperability by checking speed and memory usage in different scenarios.

The following results have been gathered from a device with the following system specifications:
- Computer Model: HP Omen 15-dc1620nd
- CPU: Intel Core i5-9300H
- GPU: GeForce RTX 2060
- RAM: 16 GB DDR4

# Measurements
### Writing and reading a number
The following tests will primarily focus on the base functionalities of communication between Lua and C++. That includes reading and writing a number, calling a Lua function from C++, calling a Lua function from C++ with parameters, and calling a Lua function from C++ with returns.

The first test measures the speed of reading and writing a number. All numbers in Lua are doubles. This means double floating point precision. So when C++ deals with numbers from Lua it will always cast them to doubles. The code for this test looks like this:
```cpp
// Read the top of the stack (which is a double) ITERATIONS amount of times
for (int j = 0; j < ITERATIONS; j++)
{
    num = lua_tonumber(L, -1);
}
```
And for writing...
```cpp
for (int j = 0; j < ITERATIONS; j++)
{
    // Push number onto the stack
    lua_pushnumber(L, 69);

    // Assign the top value of the stack to the variable 'b' and pop the top of the stack
    lua_setglobal(L, "b");
}
```
As you can see the code is run 'ITERATIONS' amount of times. This is to grab the average because the time can vary with each iteration. I also run the same for-loop 'SAMPLES' amount of times in order to get more consistent average results. This is how the code looks:
```cpp
for (int i = 0; i < SAMPLES; i++)
{
    for (int j = 0; j < ITERATIONS; j++)
    {
        //...
    }
}
```

These are the results:

![image](https://github.com/ardaboyroo/CMGT_EmbeddingLanguages/assets/97671519/58bb099b-0ff2-4895-8724-e6b8500f45f8)

As you can see on average it takes around 5,10 ms to complete 1 million read operations and 12,32 ms to complete 1 million write operations. So, on average, it takes Lua twice the amount of time to write compared to reading a number.


### Function calls
The second test measures the speed of a normal function call compared to a function call with a parameter where a double is given as the argument. The code looks like this:
```cpp
for (int i = 0; i < ITERATIONS; i++)
{
    // Load the function onto the stack
    lua_getglobal(L, "luaFunc");

    // Call the top of stack with 0 arguments and 0 returns
    lua_call(L, 0, 0);
}
```
And for a function call with a parameter...
```cpp
for (int i = 0; i < ITERATIONS; i++)
{
    // Load the function onto the stack
    lua_getglobal(L, "luaFunc2");

    // Push the argument to the stack
    lua_pushnumber(L, 1);

    // Call the top of the stack with 1 argument and 0 returns
    lua_call(L, 1, 0);
}
```