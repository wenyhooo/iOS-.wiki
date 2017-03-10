3 个 2017 年必须了解的 iOS 开源库

2017-02-08 10:29 编辑： suiling 分类：iOS开发 来源： 张嘉夫的简书 65 15668
分享 iOS开源库
招聘信息：
数字图书商城开发
iOS维护
Mac开发
应用开发工程师(iOS)
技术合伙人-后端工程师
高级iOS开发工程师
资深软件研发工程师
嵌入式软件工程师
Unity3D手游客户端主程
iOS Developer
微信书城开发
 
本文翻译自Medium，原作者为Pawe? Bia?ecki

25.png

照片版权：（Unsplash/Markus Pe）

你好，iOS 开发者们！我的名字叫 Pawe?，我是一个独立 iOS 开发者，并且是 Enter Universe 的作者。

接近两年前我发布了 27 个iOS开源库，让你的开发坐上火箭吧。这是我在这里最棒的文章了（根据 Medium 用户的反馈来看）：

006tNc79gy1fbwupkcy3mj30rs09t0u1.jpg

如果有 15.5 万人 很担心能否跨越网络上连山排海般的文字找到最棒的 iOS 开源库，那我来传递。

可以看一下我的 GitHub 主页，在这篇文章之后又星了超过 180 个 repositories，所以是时候更新我的 Medium 了。

跟 33 个 pod 打个招呼，它们会让你 2017 年的开发坐上火箭。点火发射啦。

QQ截图20170207150619.png

照片版权：（NASA/Joel Kowsky）

在文章的底部你会找到 TL;DR 即总结列表，列出了所有这些库，并且有相应的链接以及 CocoaPods 名字（如果有的话）。阅读过程中不需要记笔记。现在开始谈正事。

1.IGListKit，作者是Instagram Engineering

006tNc79gy1fbwv4heh9oj30m804w3yw.jpg

Instagram 程序员做的，IGListKit 是数据驱动的 UICollectionView 框架，为了构建快速和可扩展的列表。另外，它有助于你在 app 结束对于大量视图控制器的使用。看看这篇来自 Ray Wenderlich 的教程，关于如何在项目中实现这个库，或者读读这篇Rodrigo Cavalcante 的文章，关于迁移现有的 UITableView 到 IGListCollectionView。

Instagram/IGListKit - 为了构建快速和可扩展的列表而生的数据驱动 UICollectionView 框架

2. Realm，作者是realm.io

006tNc79gy1fbwvmxyjtcj304q01oglj.jpg

Realm是一个直接运行在手机、平板和可穿戴设备内部的移动端数据库，不只是 iOS。如果你想试一点和 Core Data 不一样的，就用 Realm。许多人说它是一个现代化的、产品已经可以替代苹果原生的解决方案。

realm/realm-cocoa - Realm 是一个移动端数据库：Core Data 和 SQLite 的替代品

3.Moya，作者是Ash Furrow

006tNc79gy1fbwvr3j88wj308y08w3yt.jpg

Moya 是你的 app 中缺失的网络层。不用再去想在哪儿（或者如何）安放网络请求，Moya 替你管理。

QQ截图20170207152703.png

Moya/Moya - 用 Swift 写的网络抽象层

4.SwiftyJSON，作者是 Pinglin Tang

Swift 界 JSON 解析之王。

把这段代码：

1
2
3
4
5
if let statusesArray = try? JSONSerialization.jsonObject(with: data, options: .allowFragments) as? [[String: Any]],
    let user = statusesArray[0]["user"] as? [String: Any],
    let username = user["name"] as? String {
    // Finally we got the username
}
变成了这段：

1
2
3
4
let json = JSON(data: dataFromNetworking)
if let userName = json[0]["user"]["name"].string {
  // Now you got your value
}
自动替你完成了可选值的拆包。

SwiftyJSON/SwiftyJSON - 在 Swift 里处理 JSON 更好的方式

5.Valet，作者是Square

Valet 允许你安全的在 iOS 或 OS X 钥匙链中存储数据，而不需要掌握任何钥匙链如何工作的知识。它支持在一台设备的多个应用（同一个开发者）间分享数据，以及在一个应用中在多个设备间利用 iCloud 进行分享。支持 Touch ID？没问题。

square/Valet - Valet 可以让你安全地在 iOS 或 OS X 钥匙链中存储数据，而不需要掌握任何钥匙链工作的知识。

6. Firebase Analytics 作者是 Google Developers

QQ截图20170207152921.png

由谷歌制作（好吧，收购），应该是 iOS 最好的免费分析解决方案。追踪 app 使用量、用户活跃度、以及事件；设置用户属性；创建自定义受众；还有更多。

Firebase Analytics | Firebase - Firebase Analytics 是一个免费 app 监测解决方案，洞察 app 用量和用户活跃度

7. AsyncDisplayKit

QQ截图20170207152957.png

Facebook 为他们的 app Paper 创造了这个异步 UI SDK。如果你想让你的 app 总是每秒用 60 帧的速度来渲染，一定要看看这个库。这儿有一篇来自 Buffer 团队的故事：

Buffer 里 iOS 的平滑滚动：如何（以及为什么）我们实现了 AsyncDisplayKit - 每年苹果的 WWDC 结束后，我们都会把最多的注意力转换到更新我们的 Buffer…

facebook/AsyncDisplayKit - iOS app 的平滑异步用户界面。

8.DZNEmptyDataSet

用户安装了你的 app 之后，就会看见一个空白的 UITableView。

DZNEmptyDataSet 帮助你避免这个情况，它提供了 Empty Data Set Pattern 的默认实现。

QQ截图20170207153150.png

dzenbot/DZNEmptyDataSet - 嵌入式 UITableView/UICollectionView 的父类类别，用于显示空的数据集，无论何时…

9. Chameleon 作者是 Vicc Alexander

QQ截图20170207153243.png

Chameleon 是一个轻量、又强大的 iOS 颜色框架。它基于“软件应用程序应该轻松地实现功能，同时保持漂亮的界面”这个想法而创建。

有了 Chameleon，你就不再需要捣鼓 RGB 值、浪费时间搞明白 app 里正确的颜色组合、以及为文本能否在 app 里不同的背景下可以被看见而烦恼。

QQ截图20170207153303.png

ViccAlexander/Chameleon - iOS 的扁平颜色框架（Obj-C 和 Swift）

10. PermissionScope，作者是Nick O’Neill

QQ截图20170207153350.png

PermissionScope 是一个 Swift 框架，为了向用户巧妙地请求权限。它不只包含简单的权限请求 UI，还有统一的权限 API 可以告诉你任意给定的系统权限的状态，当然也可以轻松地请求它们。

006tNc79gy1fbwwvze0u3j308w0fujrj.jpg

nickoneill/PermissionScope - 巧妙的 iOS 权限 UI 和 统一 API

11. FileKit 作者是 Nikolai Vazquez

QQ截图20170207153447.png

FileKit 是一个 Swift 框架，提供了简单和富有表现力的文件管理。看看使用示例。

nvzqz/FileKit - 简单和富有表现力的 Swift 文件管理

12. SwiftyUserDefaults 作者是 Radek Pietruszewski

SwiftyUserDefaults 让 user defaults 用起来很愉悦，通过结合意味深长的 Swifty API 和静态输入的益处。在一个地方定义键，轻松地使用值类型，获得额外的安全性和方便的编译时检查，这些都是免费的。

radex/SwiftyUserDefaults - NSUserDefaults 的现代化 Swift API

13. Kingfisher，作者是王巍

006tNc79gy1fbwx77r1gij30m8040t96.jpg

Kingfisher 是一个轻量、纯 Swift 的库，可以从网络中异步下载和缓存图片。

onevcat/Kingfisher

14. Hero 作者是 Luke Zhao

006tNc79gy1fbwxaeq64ej30lk0cc407.jpg

Hero 是为了构建 iOS 试图控制器过渡动画的库。它在 UIKit 繁琐的过渡动画 API 之上提供了一个层，使得自定义过渡动画对于开发人员来说是一个轻松的任务。

lkzhao/Hero - iOS 优雅的过渡动画库，用 Swift 写的。

15. Hedwig 作者是王巍

006tNc79gy1fbwxdjs10cj30m806k0tf.jpg

Hedwig 是一个 Swift 包，提供了一组高级 API，可以让你轻松地发送电子邮件到SMTP服务器。如果你打算在下一个神奇的 Swift 服务器 app里发送 email，Hedwig 可能是一个好的选择。

onevcat/Hedwig - 像老板一样发送邮件到任意 SMTP 服务器，用 Swift 编写并且是跨平台的

16. DeviceKit 作者是Dennis Weissmann

DeviceKit 是 UIDevice 的值类型替换。轻松获取设备信息和电池电量。

dennisweissmann/DeviceKit

17. Charts

QQ截图20170207153911.png

漂亮的线图、饼图、条形图、分布图、气泡图、雷达图还有更多种类，这是一个图表库。

QQ截图20170207153929.png

danielgindi/Charts - iOS/tvOS/OSX 的漂亮图表！跨平台的 MPAndroidChart 的苹果端

18. MGSwipeTableCell

一个易于使用的UITableViewCell子类，允许显示带有多种转换的可滑动按钮。

QQ截图20170207154016.png

MortimerGoro/MGSwipeTableCell

19. RandomKit 作者是 Nikolai Vazquez

QQ截图20170207154126.png

简单易用的随机数据生成。

#285: 用 RandomKit 生成随机数据 - 无论是在 app 的原型界面需要样本值，还是游戏逻辑的一些乘法器，随机…

nvzqz/RandomKit - Swift 中的随机数据生成

20. ResponseDetective

QQ截图20170207154212.png

ResponseDetective 是一个非嵌入式框架，用于拦截应用程序和服务器之间的任何传出请求和传入响应以用于调试目的。

用 ResponseDetective 让 iOS 里的 HTTP 调适更容易 - 我们很高兴地发布新的，用于HTTP调试的开源iOS工具 - ResponseDetective。你有多少次...

netguru/ResponseDetective - 网络层里的夏洛克·福尔摩斯

21. Onboard

只需几行代码，即可轻松创建漂亮，引人入胜的用户指导页体验。

861914-a07496396a99367d.gif

861914-c1a62e19cdf5d7ee.gif

mamaral/Onboard

22. Quick + Nimble 作者是 もどかしい

QQ截图20170207160131.png

Quick是 Swift 和 Objective-C 的BDD测试框架，和匹配器框架 Nimble 配合使用。

Quick/Quick - Swift （以及 Objective-C）测试框架。

Quick/Nimble - Swift 和 Objective-C 的匹配器

23. Natalie 作者是 Marcin Krzyzanowski

Natalie 生成基于 storyboard 文件的 Swift 代码，使 storyboard 和 segue 更容易使用。生成的文件减少了用字符串作为 Segue 或 Storyboard 的标识符的情况。

krzyzanowskim/Natalie - Storyboard 代码生成器（Swift）

24. RxSwift 作者是 ReactiveExtensions*

QQ截图20170207160307.png

对Swift中的 reactive 编程感兴趣？这里是RxSwift。

ReactiveX/RxSwift

25. GDPerformanceView 作者是 Daniil Gavrilov

QQ截图20170207160350.png

GDPerformanceView在状态栏上方显示 FPS，CPU 使用情况，app 和 iOS 版本，并通过 delegate 报告 FPS 和 CPU 使用情况。

dani-gavrilov/GDPerformanceView-Swift

26. Alamofire

QQ截图20170207160426.png

Alamofire 是用 Swift 写的 HTTP 网络库。

Swift 里的绝对网络指南，用 Alamofire - 自从2014年6月语言发布以来，Swift的网络已经成为争论焦点。甚至…

Alamofire/Alamofire - Swift 中 优雅的 HTTP 网络

27. SwiftyStoreKit 作者是 Andrea Bizzotto

QQ截图20170207160509.png

SwiftyStoreKit 是一个轻量的 app 内购框架，支持 iOS 8.0+，tvOS 9.0+和macOS 10.10+。

bizz84/SwiftyStoreKit

28. Timepiece 作者是 AnyType

Swift 里直观的日期处理。

naoty/Timepiece

29. CryptoSwift 作者是 Marcin Krzyzanowski

Swift 里加密相关的帮助函数实现。

krzyzanowskim/CryptoSwift - CryptoSwift 是一个不断扩充的集合，包含了标准、安全、用 Swift 实现的加密算法

30. FSCalendar

QQ截图20170207160703.png

完全自定义的 iOS 日历库，兼容 Objective-C 和 Swift。

QQ截图20170207160708.png

WenchaoD/FSCalendar

31. ImageViewer 作者是 Kristian Angyal

模仿 Twitter 的图片浏览器。

MailOnline/ImageViewer

32. PromiseKit

006tNc79gy1fbx0firjtwj30m803xq30.jpg

PromiseKit 是对于任意有 swiftc 的平台的周到和完整的 promises 实现，它有优秀的 Objective-C 桥接和赏心悦目的 iOS、macOS、tvOS 和 watchOS 专业化。

mxcl/PromiseKit - Swift 和 ObjC 的 Promises

33. Ensembles 作者是 Drew McCormack

QQ截图20170207160919.png

Ensembles 是一个 Objective-C 框架——也支持 Swift —— 它扩展了Apple的Core Data框架，为Mac OS和iOS添加了点对点同步。多个 SQLite persistent store 可以通过文件同步平台（如iCloud或Dropbox）耦合在一起。该框架可以容易地扩展以支持能够在设备之间移动文件的任何服务，包括自定义服务器。

这些库的 TL;DR 列表，供快速查询：

1.IGListKit [UICollectionView 框架] -> pod 'IGListKit', '~> 2.0.0

2.Realm [移动端数据库] -> pod 'RealmSwift’

3.Moya [抽象网络层] -> pod 'Moya', ‘8.0.0’

4.SwiftyJSON [JSON 解析] -> pod 'SwiftyJSON’

5.Valet [钥匙串帮手] -> pod 'Valet’

6.Firebase Analytics [分析] -> pod 'Firebase/Core’

7.AsyncDisplayKit [异步 UI SDK] -> pod 'AsyncDisplayKit’

8.DZNEmptyDataSet [空状态模式] -> pod 'DZNEmptyDataSet’

9.Chameleon [扁平化颜色框架] -> pod 'ChameleonFramework/Swift', :git => 'https://github.com/ViccAlexander/Chameleon.git'

10.PermissionScope [iOS 权限框架] -> pod 'PermissionScope’

11.FileKit [文件管理] -> pod 'FileKit', '~> 4.0.0’

12.SwiftyUserDefaults [user defaults 帮手] -> pod 'SwiftyUserDefaults’

13.Kingfisher [下载图片] -> pod 'Kingfisher', '~> 3.0’

14.Hero [自定义试图控制器过渡动画] -> pod 'Hero’

15.Hedwig [发送 email]

16.DeviceKit [设备信息] -> pod 'DeviceKit', '~> 1.0’

17.Charts [图表] -> pod 'Charts’

18.MGSwipeTableCell [可以滑动的 table cells] -> pod 'MGSwipeTableCell’

19.RandomKit [随机生成数字] -> pod 'RandomKit', '~> 3.0.0’

20.ResponseDetective [调适网络请求] -> pod 'ResponseDetective’

21.Onboard [用户指导页] -> pod 'Onboard’

22.Quick + Nimble [BDD 测试] -> pod 'Quick’

pod 'Nimble’

23.Natalie [从 storyboard 生成代码]

24.RxSwift [reactive 编程] -> pod 'RxSwift', '~> 3.0’

25.GDPerformanceView [实时 FPS and CPU 用量] -> pod 'GDPerformanceView-Swift', '~> 1.1.0’

26.Alamofire [网络] -> pod 'Alamofire', '~> 4.3’

27.SwiftyStoreKit [app 内购] -> pod 'SwiftyStoreKit’

28.Timepiece [date 帮手] -> pod 'Timepiece’

29.CryptoSwift [加密] -> pod 'CryptoSwift’

30.FSCalendar [日历] -> pod 'FSCalendar’

31.ImageViewer [模仿 Twitter 的图片查看器] -> pod 'ImageViewer’

32.PromiseKit [promises] -> pod 'PromiseKit', '~> 4.0’

33.Ensembles [Core Data 同步] -> pod 'Ensembles’
