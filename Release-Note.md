### 版本 1.2.1 (2015 年 2 月 25 日)

- 《@autoclosure 和 ??》以及其他出现 `@autoclosure` 的章节中，将 `@autoclosure` 的位置进行了调整。现在 `@autoclosure` 作为参数名的修饰，而非参数类型的修饰。
- 《闭包歧义》] Swift 1.2 中闭包歧义的使用将由编译器给出错误。在保留 Swift 1.1 及之前的讨论的前提下，补充说明了 Swift 1.2 版本以后的闭包歧义的处理和避免策略。
- 《获取对象类型》删除了过时内容和已经无效的黑科技，补充了 `dynamicType` 对内建 Swift 类型的用法说明。
- 《单例》现在可以直接使用类常量/变量，因此更新了推荐的单例写法。
- 《static 和 class》中更新了类常/变量的用法。
- 《@UIApplicationMain》中 `C_ARGC` 和 `C_ARGV` 分别被 `Process.argc` 和 `Process.unsafeArgv` 替代。
- 《COpaquePointer 和 CFunctionPointer》更新了一处 API 的参数名。
- 《类型转换》使用意义明确的 Swift 1.2 版本的 `as!` 进行强制转换。
- 《数学和数字》作为补充，添加了 `Darwin` 中判定 NAN 的方法 `isnan`。
- 《Swift 命令行工具》中新增了新版本中不需要 `xcrun` 的说明。
- 《方法参数名称省略》中的一处 API 的 unwrap 更新。
- 《C 代码调用和 @asmname》修正了一个头文件引入的错误。

### 版本 1.2.0 (2015 年 2 月 10 日)

- 《static 和 class》一节针对 Swift 1.2 进行了更新。Swift 1.2 中 protocol 中定义的“类方法”需要使用 static 而非 class。
- 《多类型和容器》中的错别字，“不知名”应该为“不指明”。
- 《内存管理，weak 和 unowned》 中标注例子中标注错误，标注中的逗号应该是冒号。
- 《Reflection 和 MirrorType》一节代码中遗漏了一个引号。
- 《Any 和 AnyObject》 修正了一处赋值时的代码警告。

## 版本 1.1.2 (2014 年 12 月 2 日)
- 《default 参数》中的错别字，“常亮”应该为“常量”。
- 《Selector》中示例代码 `func aMethod(external paramName: String) { ... }` 中 `String` 应为 `AnyObject!`，否则会导致程序崩溃（因为 Swift 的原生 `String` 并没有实现 `NSCopying`）。
- 《获取对象类型》 中由于 API 变更，使用 `objc_getClass` 和 objc runtime 获取对象类型的方法已经不再有效。新的 API 需要与 `UnsafePointer` 有关，已经超出章节内容，故将该部分内容删除。
- 《多类型和容器》 中由于 Swift 类型推断和字面量转换的改善，原来的陷阱基本都已经消除，因此本节进行了一些简化，去掉了过时的内容。

## 版本 1.1.1 (2014 年 11 月 7 日)

- 《闭包歧义》中的内容在 Swift 1.1 中已经发生了变化，因此重写了这一节。
- 将代码示例中的 `toRaw()` 和 `fromRaw()` 按照 Swift 1.1 的语法改为了 `rawValue` 和对应的 `init` 方法。

## 版本 1.1.0 (2014 年 10 月 21 日)

针对 Xcode 6.1 和 Swift 1.1 的更新。

- 《属性访问控制》中“Swift 中的 swift 和其他大部分语言不太一样” 应为 “Swift 中的 private 和其他大部分语言不太一样”
- 《代码组织和 Framework》中 “开发中我们所使以的第三方框” 改为 “开发中我们所使用的第三方框”
- 《方法名称参数省略》中 “使用自动覆盖的方式” 应为 “使用原子写入的方式”
- 《内存管理，weak 和 unowned》中对 unowed 的表述不当，进行了修正
- 《字面量转换》的内容完全重写，更新为适应 Swift 1.1 版本。
- 《Any 和 AnyObject》一节作出修正，Any 现在可以支持方法类型了。
- 《初始化返回 nil》一节作出修正，在本书 1.0.1 版本的基础上，进一步更改了部分内容的表述，使其更适应 Swift 1.1 中关于可失败的初始化方法的修改。

## 版本 1.0.1 (2014 年 9 月 25 日)

- 《多类型和容器》中在 `let mixed: [Printable]` 处有个字面量转换的小陷阱，在是否导入 `Foundation` 时存在一个有趣的差别，对这部分进行了一定补充说明；
- 《将 protocol 的方法声明为 mutating》中 `blueColor()!` -> `blueColor()`。`blueColor()` 返回的已经是 `UIColor` 而不是 `UIColor?`；
- 《typealias 和泛型接口》中有误字 “wei”，删除；
- 《Optional Chaining 文字错误》 它们的等价的 -> 它们是等价的；
- 《Swift 命令行工具》中示例代码 xcrun swift MyClass.swift main.swift 应当为 xcrun swiftc MyClass.swift main.swift；
- 《内存管理，weak和unowned》笔误，“变量一定需要时 Optional 值” 中 “时” 应当为 “是”。

## 版本 1.0.0 (2014 年 9 月 19 日)