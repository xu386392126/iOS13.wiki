**一、新增feature**
**1、夜间模式/深色外观(Dark Mode)**

(1)图片适配
打开 Assets.xcassets
把图片拖拽进去，我们可以看到这样的页面
(https://user-gold-cdn.xitu.io/2019/6/4/16b218a0a63e2edf?imageView2/0/w/1280/h/960/ignore-error/1)
然后我们在右侧工!具栏中点击最后一栏，点击 Appearances 选择 Any, Dark，如图所示
我们把 DarkMode 的图片拖进去，如图所示
最后我们加上 ImageView 的代码

`imageView.image = UIImage(named: "icon")`

(2)UIKit
DarkMode 主要从两个方面来适配，一是颜色，二是图片，适配的代码不是很多，接下来让我们一起来看看具体是怎么操作的吧。
颜色适配
iOS 13 之前 UIColor 只能表示一种颜色，从 iOS 13 开始 UIColor 是一个动态的颜色，它可以在 LightMode 和 DarkMode 拥有不同的颜色。
iOS 13 下 UIColor 增加了很多动态颜色，我们来看下用系统提供的颜色能实现怎么样的效果。

参考资源：https://developer.apple.com/videos/play/wwdc2019/214/
        https://developer.apple.com/documentation/xcode_release_notes/xcode_11_release_notes?language=objc

**二、其他cocoa 接口更新**

1、UITextField 的私有属性 _placeholderLabel 被禁止访问了

`[self.textField setValue:self.placeholderColor forKeyPath:@"_placeholderLabel.textColor"];`

居然崩溃了，错误信息如下

'Access to UITextField's _placeholderLabel ivar is prohibited. This is an application bug'

解决方案:

`UITextField有个attributedPlaceholder的属性，我们可以自定义这个富文本来达到我们需要的结果。NSMutableAttributedString *placeholderString = [[NSMutableAttributedString alloc] initWithString:placeholder attributes:@{NSForegroundColorAttributeName : self.placeholderColor}];_textField.attributedPlaceholder = placeholderString;`

iOS 13 通过 KVC 方式修改私有属性，有 Crash 风险，谨慎使用！并不是所有KVC都会Crash，要尝试！

2、控制器的 modalPresentationStyle 默认值变了

查阅了下 UIModalPresentationStyle枚举定义，赫然发现iOS 13新加了一个枚举值：`typedef NS_ENUM(NSInteger, UIModalPresentationStyle) {    UIModalPresentationFullScreen = 0,    UIModalPresentationPageSheet API_AVAILABLE(ios(3.2)) API_UNAVAILABLE(tvos),    UIModalPresentationFormSheet API_AVAILABLE(ios(3.2)) API_UNAVAILABLE(tvos),    UIModalPresentationCurrentContext API_AVAILABLE(ios(3.2)),    UIModalPresentationCustom API_AVAILABLE(ios(7.0)),    UIModalPresentationOverFullScreen API_AVAILABLE(ios(8.0)),    UIModalPresentationOverCurrentContext API_AVAILABLE(ios(8.0)),    UIModalPresentationPopover API_AVAILABLE(ios(8.0)) API_UNAVAILABLE(tvos),    UIModalPresentationBlurOverFullScreen API_AVAILABLE(tvos(11.0)) API_UNAVAILABLE(ios) API_UNAVAILABLE(watchos),    UIModalPresentationNone API_AVAILABLE(ios(7.0)) = -1,    UIModalPresentationAutomatic API_AVAILABLE(ios(13.0)) = -2,};`

解决方案

如果你完全接受苹果的这个默认效果，那就不需要去修改任何代码。如果，你原来就比较细心，已经设置了modalPresentationStyle的值，那你也不会有这个影响。对于想要找回原来默认交互的同学，直接设置如下即可：self.modalPresentationStyle = UIModalPresentationOverFullScreen;

3、MPMoviePlayerController 在iOS 13已经不能用了

`'MPMoviePlayerController is no longer available. Use AVPlayerViewController in AVKit.'`

解决方案:

既然不能再用了，那只能换掉了。替代方案就是AVKit里面的那套播放器。

4、iOS 13 DeviceToken有变化

`NSString *dt = [deviceToken description];dt = [dt stringByReplacingOccurrencesOfString: @"<" withString: @""];dt = [dt stringByReplacingOccurrencesOfString: @">" withString: @""];dt = [dt stringByReplacingOccurrencesOfString: @" " withString: @""];`
这段代码运行在 iOS 13 上已经无法获取到准确的DeviceToken字符串了，iOS 13 通过[deviceToken description]获取到的内容已经变了。

解决方案

`- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken{  `
  `if (![deviceToken isKindOfClass:[NSData class]]) return;    const unsigned *tokenBytes = [deviceToken bytes];    NSString *hexToken = [NSString stringWithFormat:@"%08x%08x%08x%08x%08x%08x%08x%08x",                          ntohl(tokenBytes[0]), ntohl(tokenBytes[1]), ntohl(tokenBytes[2]),                          ntohl(tokenBytes[3]), ntohl(tokenBytes[4]), ntohl(tokenBytes[5]),                          ntohl(tokenBytes[6]), ntohl(tokenBytes[7])];    NSLog(@"deviceToken:%@",hexToken);`
`}`

5、Sign in with Apple -提供第三方登录的注意啦

如果你的应用使用了第三方登录，那么你可能也需要加下 「Sign in with Apple」Sign In with Apple will be available for beta testing this summer. It will be required as an option for users in apps that support third-party sign-in when it is commercially available later this year.

6、即将废弃的 LaunchImage
从 iOS 8 的时候，苹果就引入了 LaunchScreen，我们可以设置 LaunchScreen来作为启动页。当然，现在你还可以使用LaunchImage来设置启动图。不过使用LaunchImage的话，要求我们必须提供各种屏幕尺寸的启动图，来适配各种设备，随着苹果设备尺寸越来越多，这种方式显然不够 Flexible。而使用 LaunchScreen的话，情况会变的很简单， LaunchScreen是支持AutoLayout+SizeClass的，所以适配各种屏幕都不在话下。注意啦⚠️，从2020年4月开始，所有使⽤ iOS13 SDK的 App将必须提供 LaunchScreen，LaunchImage即将退出历史舞台。

**三、使用上新特性**

这篇文章写的挺全面的，https://www.jianshu.com/p/cef65a148830