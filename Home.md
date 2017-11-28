# 属性

所有Bees的属性都是通过对应View等对象的 .bee 属性之下。比如：
```swift
view.bee.left // view 的左边。
layoutGuide.bee.bottom // layoutGuide 的 底部。
```
Bees 可以通过链式调用，一次访问多个属性。
```swift
view.bee.left.top.width.height
```

Bees 支持的标准属性如下：
- `width`
- `height`
- `top`
- `right`
- `bottom`
- `left`
- `leading`
- `trailing`
- `centerX`
- `centerY`
- `lastBaseline`

在iOS上还支持：
- `firstBaseline`
- `leftMargin`
- `rightMargin`
- `topMargin`
- `bottomMargin`
- `leadingMargin`
- `trailingMargin`
- `centerXWithinMargins`
- `centerYWithinMargins`

Bees还提供了一些额外的[扩展属性](https://github.com/hongcaiyu/Bees/wiki/%E6%89%A9%E5%B1%95%E5%B1%9E%E6%80%A7)

# 运算符
## ==&emsp;>=&emsp;<=

使用这些运算符来来创建约束前<**不需**>要调用
```swift
view.translatesAutoresizingMaskIntoConstraints = false
```
在创建约束之后也<**不用**>手动添加约束或者激活约束
```swift
layoutConstraint.isActive = true
```

Bees 会帮你完成上面👆两个调用。

### 使用==&emsp;>=&emsp;<=来创建一个或者多个约束。

创建约束
```swift
view1.bee.left == view2.bee.left //view1的左边等于view2的左边。
view1.bee.left >= view2.bee.left //view1的左边大于等于view2的左边。
view1.bee.width <= view2.bee.width //view1的宽度小于等于view2的宽度。
view1.bee.width == 100 //view1的宽度=100
```

同时创建多个约束
```swift
view1.bee.width.height == [100, 200] //view1的宽度=100,高度=200
view1.bee.width.height == 100 //view1的宽度=100,高度=100
view1.bee.left.top == view2.bee.left.top //view1的左边等于view2的左边，view1的上边等于view2的上边。
```
取得约束
```swift
// 返回值类型为[NSLayoutConstraint]，constraints约束数组里的约束顺序为属性链从左到右的顺序。
let constraints = view1.bee.left.top == view2.bee.left.top 
```

## +&emsp;-&emsp;*&emsp;/
### 使用以上运算符完成对约束的调整
```swift
view1.bee.width == view2.bee.width * 2 //view1的宽度等于view2的宽度 * 2。
view1.bee.width * 2 == view2.bee.width //view1的宽度等于view2的宽度 / 2。
view1.bee.width == view2.bee.width / 2 //view1的宽度等于view2的宽度 / 2。
view1.bee.width / 2 == view2.bee.width //view1的宽度等于view2的宽度 * 2。

//类似的
view1.bee.width == view2.bee.width + 100 //view1的宽度等于view2的宽度 + 100。
```
对链式组合的多个属性运算时，运算会作用于多个属性之上。
```swift
view1.bee.width.height == view2.bee.width.height * 2 //view1的宽度和高度都等于view2的宽度和高度 * 2。
```
运算优先级
```swift
//如果view2的宽度为100
view1.bee.width == view2.bee.width * 2 + 100 //view1的宽度等于view2的宽度 * 2 + 100。view的宽度 = 300。
view1.bee.width == (view2.bee.width + 100) * 2 //)view1的宽度等于view2的宽度 + 100) * 2。view的宽度 = 400。
```
### 对链式组合的多个属性分别调整

比如：
```swift
view1.bee.left.bottom == view2.bee.left.add(10).bottom.sub(10) 
```
相当于：
```swift
view1.bee.left == view2.bee.left + 10
view1.bee.bottom == view2.bee.bottom - 10
```

所有单独调整约束的方法如下：
```swift
public func add(_ constant: CGFloat) -> Bee       // +
public func sub(_ constant: CGFloat) -> Bee       // -
public func mul(_ multiplier: CGFloat) -> Bee     // *
public func div(_ divisor: CGFloat) -> Bee        // /
```
## ~
使用~对约束的优先级进行调整。
```swift
view1.bee.width == view2.bee.width ~ .required
view1.bee.width == view2.bee.width ~ 750
```
详细的优先级设定在：[优先级](https://github.com/hongcaiyu/Bees/wiki/%E4%BC%98%E5%85%88%E7%BA%A7)