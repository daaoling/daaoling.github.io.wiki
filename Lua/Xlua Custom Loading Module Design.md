# Xlua Custom Loading Module Design

## require

### load a module example

``` requrie(moduleName) ```

### load sequence flow

firstly, require is a function
```
package.loaded 
{
    _G 
    { 
        require =  function: 0x003c3990
    }
}
```

pseudo code
```
function require(moduleName)
  if not package.loaded[moduleName] then
    local loader = findloader(moduleName)
    if loader == nil then
        error(" loader == nil ", moduleName)
    end 
    
    package.loaded[moduleName] = true? notice this why here is true ?
    
    local res = loader(moduleName)
    if res ~= nil then
      package.loaded[moduleName] = res
    end
  end
  return package.loaded[moduleName]
end
```

### how to find a loder

```
package 
{
    loaded	:	table: 0x00332468
    loaders	:	table: 0x00333418 
    
    preload	:	table: 0x00333d88
    
    path : ""
    
    cpath	:   ""
    loadlib	:	function: 0x00333358
    
}
```
**use package.loaders**

![image_1b7uejdqvse921o1tqt561rr113.png-67.1kB][1]

here is debug watch window

![image_1b7uepnt1tciuua139317s6lj81g.png-30.2kB][2]

### some tip, why can require "moduleName" or require(moduleName)

![image_1b7ueriok1n001oc21t6fjrann51t.png-57.1kB][3]

## tolua sequence flow 

![image_1b7uhv3pftsdr9t1foplpph8g9.png-32.6kB][4]


  [1]: http://static.zybuluo.com/daaoling/ybt913tqg0zlz8qd0zytxvs7/image_1b7uejdqvse921o1tqt561rr113.png
  [2]: http://static.zybuluo.com/daaoling/h8gq1zdy0kmqy6vfkc37fxx7/image_1b7uepnt1tciuua139317s6lj81g.png
  [3]: http://static.zybuluo.com/daaoling/7v0am2g7s3it4ekr6nud3yzs/image_1b7ueriok1n001oc21t6fjrann51t.png
  [4]: http://static.zybuluo.com/daaoling/q9xe7xxlyjfz59ye9sw5mis0/image_1b7uhv3pftsdr9t1foplpph8g9.png