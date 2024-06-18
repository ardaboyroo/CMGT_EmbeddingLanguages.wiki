# Description
Embedding languages involves integrating one programming language within another to take advantage of the strengths and features of both. This technique allows a host language to include and execute code written in another (embedded) language. The embedded language typically handles specific tasks that are more efficiently managed or expressed within its syntax and capabilities. This report explores and discusses the speed of interoperability between Lua and C++ (as the host programming language).

### Justification

Embedding Lua into C++ offers several key benefits, making development more flexible, faster, and easier to manage. Lua is a lightweight and efficient scripting language that works well with C++, allowing for quick changes and testing. This is especially useful in game development, where game rules, character behaviour, and event scripting can be done in Lua. This means designers can make adjustments without needing deep programming knowledge. As Tim Sweeney from Epic Games says, "The ability to script in a high-level language is invaluable. It allows non-programmers to directly contribute to game development" (Sweeney, 2005).

Lua is very efficient, using little memory and running quickly, which is important for performance-heavy applications. For example, Blizzard Entertainment used Lua to handle the user interface in World of Warcraft, allowing players to customize their interfaces without slowing down the game (Blizzard Entertainment, 2005). This efficiency is vital for keeping high performance in real-time systems like games. Lua’s simple interface with C++ makes it easy to embed, letting the two languages work together smoothly. Adobe Lightroom uses Lua for scripting, enabling users to automate tasks and enhance the software’s functionality (Adobe Systems, 2007). Abstracting the functionalities of a program written in a complex language to a more simple and user-friendly language offers great benefits.

### References:

- Sweeney, T. (2005). On the value of scripting in game development. Epic Games.
- Blizzard Entertainment. (2005). World of Warcraft UI customization using Lua.
- Adobe Systems. (2007). Lua scripting in Adobe Lightroom.

The prototype uses the latest lua54.dll library from [lua.org](https://lua.org/). The base code for this prototype can be found [here](https://github.com/ardaboyroo/CMGT_EmbeddingLanguages/blob/main/LuaEmbedding.cpp).

### Evaluation Proposal:

Embed Lua into C++ and benchmark the interoperability by checking speed and memory usage in different scenarios.

&nbsp;

The following results have been gathered from a device with the following system specifications:
- Computer Model: HP Omen 15-dc1620nd
- CPU: Intel Core i5-9300H
- GPU: GeForce RTX 2060
- RAM: 16 GB DDR4

# Measurements
### Writing and reading a number
The following tests will primarily focus on the base functionalities of communication between Lua and C++. That includes reading and writing a number, calling a Lua function from C++, calling a Lua function from C++ with parameters, and calling a Lua function from C++ with returns.

The first test measures the speed of reading and writing a number. All numbers in Lua are doubles. This means double floating point precision. So when C++ deals with numbers from Lua it will always cast them to doubles. The code for this test looks like this:

&nbsp;

Lua code
```lua
a = 5
```

&nbsp;


C++ code
```cpp
// Load the object onto the stack
lua_getglobal(L, "a");

// Read the top of the stack (which is a double) ITERATIONS amount of times
for (int j = 0; j < ITERATIONS; j++)
{
    num = lua_tonumber(L, -1);
}
```

&nbsp;

And for writing...

&nbsp;

Lua code
```lua
b = 99
```

&nbsp;

C++ code
```cpp
for (int j = 0; j < ITERATIONS; j++)
{
    // Push number onto the stack
    lua_pushnumber(L, 69);

    // Assign the top value of the stack to the variable 'b' and pop the top of the stack
    lua_setglobal(L, "b");
}
```

&nbsp;

As you can see the code is run 'ITERATIONS' amount of times. This is to grab the average because the time can vary with each iteration. I also run the same for-loop 'SAMPLES' amount of times to get more consistent average results. The value of 'ITERATIONS' and 'SAMPLES' can be found in the [Config](https://github.com/ardaboyroo/CMGT_EmbeddingLanguages/blob/main/Config.hpp) file. For this test, I used a SAMPLES count of 1000 and an ITERATIONS count of 1000000. This is how the code looks:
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

As you can see on average it takes around 5,10 milliseconds to complete 1 million read operations and 12,32 milliseconds to complete 1 million write operations. So, on average, it takes Lua twice the amount of time to write compared to reading a number.


### Function calls
The second test measures the speed of a normal function call compared to a function call with a parameter where a double is given as the argument. In both of the functions is a simple addition operation. The code looks like this:

&nbsp;

Lua code
```lua
x = 0
function luaFunc()
    x = x + 1
end
```

&nbsp;

C++ code
```cpp
for (int i = 0; i < ITERATIONS; i++)
{
    // Load the function onto the stack
    lua_getglobal(L, "luaFunc");

    // Call the top of the stack with 0 arguments and 0 returns
    lua_call(L, 0, 0);
}
```

&nbsp;

And for a function call with a parameter...

&nbsp;

Lua code
```lua
y = 0
function luaFunc2(arg)
    y = y + arg
end
```

&nbsp;

C++ code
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

These are the results:

![image](https://github.com/ardaboyroo/CMGT_EmbeddingLanguages/assets/97671519/e241d643-a4cf-408f-9034-ce373e894972)

As you can see it takes a significant amount of time to call 1 million Lua functions from C++ compared to reading and writing a number, namely 50,46 milliseconds. But when comparing 1 million normal function calls against 1 million function calls with a parameter it is intriguing that it only takes around 6 milliseconds longer. Even though, when looking at the code there is an extra operation.

The last and third test measures the speed between normal function calls and function calls with a return. Since the same measurement for normal function calls is used I won't provide the code. The code for a function call with a return looks like this.

&nbsp;

Lua code
```lua
z = 10
function luaFunc3()
    return z
end
```

&nbsp;

C++ code
```cpp
for (int i = 0; i < ITERATIONS; i++)
{
    // Load the function onto the stack
    lua_getglobal(L, "luaFunc3");

    // Call the top of the stack with 0 arguments and 1 return
    lua_call(L, 0, 1);

    // Cast the top of the stack to a number (assumed that it is a number)
    num = lua_tonumber(L, -1);

    // Pop the returned value from the stack
    lua_pop(L, 1);
}
```

These are the results:

![image](https://github.com/ardaboyroo/CMGT_EmbeddingLanguages/assets/97671519/8ba79feb-ba10-44fe-9c55-7853468171ba)

Surprisingly, function calls with a return are on average 5 milliseconds faster compared to normal function calls. Even when looking at the C++ code a normal function call only requires two operations compared to four operations of a function call with one return. One reason that could explain this difference is that in the Lua code of the normal function call, there is a math operation. Meanwhile, the function with a return only returns a number and does no additional operation.

# Sugestions for further improvements
When conducting more tests, the code should only focus on one task at a time. For example, when comparing function speed the function should not do any operations and should only focus on the call and return speed. Also, the tests should be conducted on different machines with different workloads in order the measure the performance more accurately. One major measurement I wanted to include was memory usage, however, the Visual Studio profiling tool couldn't provide any useful values. When I wrote my own memory profiling tool it gave a lot of inconsistencies and inaccuracies. So I chose to leave those measurements out of this report.