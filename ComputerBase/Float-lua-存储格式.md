## Start

https://www.lua.org/pil/2.3.html
里面有一句话让我费解
there is no rounding error at all (unless the number is greater than 100,000,000,000,000).

## 了解 IEEE754 format
float 
  1 8 23
double
  1 11 52
    exponent  mantissa


## 了解编码转换

HOW TO: Convert Decimal to IEEE-754 Single-Precision Binary
https://www.youtube.com/watch?v=tx-M_rqhuUA

Convert IEEE-754 Single-Precision Binary to Decimal
https://www.youtube.com/watch?v=4DfXdJdaNYs

## 总结

也就是说 lua => double 用来存整数的话
那么 double 的整数精度 最多就是 2^52 =  4503 5996 2737 0496  
也就是十进制 [10^15，10^16] 之间, 如果超了 整数精度就无法保证了



http://www.ruanyifeng.com/blog/2010/06/ieee_floating-point_representation.html