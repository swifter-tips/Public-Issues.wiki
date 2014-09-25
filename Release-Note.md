## 版本 1.0.1 (2014 年 9 月 25 日)

- 《多类型和容器》中在 `let mixed: [Printable]` 处有个字面量转换的小陷阱，在是否导入 `Foundation` 时存在一个有趣的差别，对这部分进行了一定补充说明；
- 《将 protocol 的方法声明为 mutating》中 `blueColor()!` -> `blueColor()`。`blueColor()` 返回的已经是 `UIColor` 而不是 `UIColor?`；
- 《typealias 和泛型接口》中有误字 “wei”，删除；
- 《Optional Chaining 文字错误》 它们的等价的 -> 它们是等价的；
- 《Swift 命令行工具》中示例代码 xcrun swift MyClass.swift main.swift 应当为 xcrun swiftc MyClass.swift main.swift；
- 《内存管理，weak和unowned》笔误，“变量一定需要时 Optional 值” 中 “时” 应当为 “是”。

## 版本 1.0.0 (2014 年 9 月 19 日)