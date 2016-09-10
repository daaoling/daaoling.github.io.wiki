# lua快速入门2_让我们学一点高深的东西

## Function (I'm also a regular type)

### define function

Functions are created with the function keyword as follows:
    
    function ( args ) body end

---

### function surger syntax

Although Lua lets us use functions freely like any other value, we will usually just want to give them a name (by storing them in a variable) and use them by that name. 
Lua has some syntax sugar to make storing a function in a variable look nicer:

    function f(...)
    end

    -- is equivalent to:

    f = function (...)
    end

## Tables (contains all)

define table


Tables are created using table constructors, which are defined using curly brackets, e.g. { } . To define an empty table we can do the following.
    
    > t = {}    -- construct an empty table and assign it to variable "t"

as array
as list
as key-value map

## Object Orientation

### Metatables

We use the function setmetatable() to make a table act as a metatable for a certain object.

    local x = {value = 5} -- creating local table x containing one key,value of value,5

    local mt = {
    __add = function (lhs, rhs) -- "add" event handler
        return { value = lhs.value + rhs.value }
    end
    }

    setmetatable(x, mt) -- use "mt" as the metatable for "x"

    local y = x + x

    print(y.value) --> 10  -- Note: print(y) will just give us the table code i.e table: <some tablecode>

    local z = y + y -- error, y doesn't have our metatable. this can be fixed by setting the metatable of the new object inside the metamethod

More events

    __index
    __newindex

---

### How To Define Class

Create Simple Class

    MClass = {}
    MClass.__index = MClass

    function MClass.New(x)
        local self = setmetatable({},MClass)
        self.x = x
        return self
    end

    function MClass.Show(self)
        print(self.x)
    end

    function MClass:Show2()
        print(self.x)
    end


    mclass = MClass.New(2)
    mclass.Show(mclass)
    -- or this to save 1 arg
    mclass2 = MClass.New(3)
    mclass2:Show2()

