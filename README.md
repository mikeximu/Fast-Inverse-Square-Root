# Fast-Inverse-Square-Root
Fast Inverse Square Root
```
package main

import (
    "fmt"
    "math"
    "unsafe"
)

func Q_rsqrt(number float32) float32 {
    threehalfs := float32(1.5)

    x2 := number * 0.5
    y := number

    // 将 float32 位级转换为 int32
    i := *(*uint32)(unsafe.Pointer(&y))

    // 魔法数位操作
    i = 0x5f3759df - (i >> 1)
    y = *(*float32)(unsafe.Pointer(&i))

    // 一次牛顿迭代提升精度（可多次迭代）
    y = y * (threehalfs - (x2 * y * y))

    return y
}

func main() {
    v := float32(4.0)
    fmt.Println("Fast InvSqrt:", Q_rsqrt(v))
    fmt.Println("math.Sqrt:", 1/math.Sqrt(float64(v)))
}
```

rust version:

```
fn q_rsqrt(number: f32) -> f32 {
    let x2 = number * 0.5;
    let threehalfs = 1.5_f32;

    let mut i = number.to_bits();     // f32 → u32 原始bit
    i = 0x5f3759df - (i >> 1);        // 魔法数
    let mut y = f32::from_bits(i);    // u32 → f32

    // 牛顿迭代
    y = y * (threehalfs - (x2 * y * y));

    y
}

fn main() {
    let v = 4.0_f32;
    println!("Fast InvSqrt = {}", q_rsqrt(v));
    println!("True 1/sqrt = {}", 1.0 / v.sqrt());
}
```
