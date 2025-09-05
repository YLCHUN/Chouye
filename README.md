# Chouye

[![Version](https://img.shields.io/cocoapods/v/Chouye.svg?style=flat)](https://cocoapods.org/pods/Chouye)
[![License](https://img.shields.io/cocoapods/l/Chouye.svg?style=flat)](https://cocoapods.org/pods/Chouye)
[![Platform](https://img.shields.io/cocoapods/p/Chouye.svg?style=flat)](https://cocoapods.org/pods/Chouye)
[![Swift](https://img.shields.io/badge/Swift-5.0-orange.svg)](https://swift.org)
[![iOS](https://img.shields.io/badge/iOS-12.0+-blue.svg)](https://developer.apple.com/ios/)

一个用于管理 iOS 明暗模式切换的动态库，支持自动适配系统主题。Chouye 提供了简单易用的 API 来创建和管理支持明暗模式的图片和视图。

## 特性

- 🌓 **自动明暗模式适配** - 根据系统主题自动切换图片和视图样式
- 🖼️ **动态图片管理** - 支持为不同主题提供不同的图片资源
- 🎨 **视图主题回调** - 当主题变化时自动执行自定义代码
- ⚡ **高性能** - 使用运行时技术优化性能
- 🔧 **简单易用** - 提供简洁的 API 接口
- 📱 **兼容性好** - 支持 iOS 12.0+ 和 Swift 5.0+

## 安装

### CocoaPods

在您的 `Podfile` 中添加：

```ruby
pod 'Chouye'
```

然后运行：

```bash
pod install
```

## 使用方法

### 动态图片

#### 1. 创建支持明暗模式的图片

```swift
import Chouye

// 方法一：使用闭包提供不同主题的图片
let dynamicImage = UIImage.image { style in
    switch style {
    case .light:
        return UIImage(named: "light_image")!
    case .dark:
        return UIImage(named: "dark_image")!
    case .unspecified:
        return UIImage(named: "light_image")!
    @unknown default:
        return UIImage(named: "light_image")!
    }
}

// 方法二：直接指定明暗模式图片
let dynamicImage2 = UIImage.chouye(
    light: UIImage(named: "light_image"),
    dark: UIImage(named: "dark_image")
)
```

#### 2. 使用动态图片

```swift
let imageView = UIImageView()
imageView.image = dynamicImage

// 图片会根据系统主题自动切换
```

#### 3. 检查图片是否为动态图片

```swift
if imageView.image?.isChouye == true {
    print("这是一个动态图片")
}

// 获取原始图片
let rawImage = imageView.image?.chouyeRaw
```

### 视图主题回调

#### 1. 为视图设置主题变化回调

```swift
let customView = UIView()

customView.chouyeBlock = { view in
    // 当主题变化时执行此代码
    if #available(iOS 13.0, *) {
        switch view.traitCollection.userInterfaceStyle {
        case .light:
            view.backgroundColor = .white
            view.layer.borderColor = UIColor.black.cgColor
        case .dark:
            view.backgroundColor = .black
            view.layer.borderColor = UIColor.white.cgColor
        case .unspecified:
            view.backgroundColor = .systemBackground
        @unknown default:
            view.backgroundColor = .systemBackground
        }
    }
}
```

#### 2. 在主题变化时更新子视图

```swift
let containerView = UIView()

containerView.chouyeBlock = { view in
    // 更新所有子视图的样式
    for subview in view.subviews {
        if let label = subview as? UILabel {
            if #available(iOS 13.0, *) {
                switch view.traitCollection.userInterfaceStyle {
                case .light:
                    label.textColor = .black
                case .dark:
                    label.textColor = .white
                case .unspecified:
                    label.textColor = .label
                @unknown default:
                    label.textColor = .label
                }
            }
        }
    }
}
```

## 高级用法

### 自定义图片提供者

```swift
// 创建复杂的图片提供逻辑
let customImage = UIImage.image { style in
    // 可以根据其他条件动态选择图片
    let isHighContrast = UIAccessibility.isDarkerSystemColorsEnabled
    
    switch (style, isHighContrast) {
    case (.light, true):
        return UIImage(named: "light_high_contrast")!
    case (.light, false):
        return UIImage(named: "light_normal")!
    case (.dark, true):
        return UIImage(named: "dark_high_contrast")!
    case (.dark, false):
        return UIImage(named: "dark_normal")!
    case (.unspecified, _):
        return UIImage(named: "light_normal")!
    @unknown default:
        return UIImage(named: "light_normal")!
    }
}
```

### 批量设置主题回调

```swift
extension UIView {
    func setupThemeAwareSubviews() {
        // 为所有子视图设置主题回调
        for subview in subviews {
            subview.chouyeBlock = { view in
                self.updateViewForCurrentTheme(view)
            }
        }
    }
    
    private func updateViewForCurrentTheme(_ view: UIView) {
        if #available(iOS 13.0, *) {
            switch traitCollection.userInterfaceStyle {
            case .light:
                // 浅色主题样式
                break
            case .dark:
                // 深色主题样式
                break
            case .unspecified:
                // 默认样式
                break
            @unknown default:
                break
            }
        }
    }
}
```

## 技术实现

Chouye 使用以下技术实现：

- **运行时技术** - 使用 Objective-C 运行时创建动态子类
- **方法交换** - 通过 Method Swizzling 拦截系统方法
- **关联对象** - 使用 Associated Objects 存储自定义属性
- **线程安全** - 使用 DispatchQueue 确保线程安全

## 系统要求

- iOS 12.0+
- Swift 5.0+
- Xcode 11.0+

## 注意事项

1. **iOS 13.0+ 功能** - 部分功能仅在 iOS 13.0 及以上版本可用
2. **内存管理** - 库会自动管理内存，无需手动释放
3. **性能考虑** - 动态图片会稍微增加内存使用，但提供了更好的用户体验
4. **兼容性** - 在 iOS 13.0 以下版本，库会优雅降级

## 许可证

Chouye 使用 MIT 许可证。详情请查看 [LICENSE](LICENSE) 文件。

## 作者

- **YLCHUN** - *初始工作* - [GitHub](https://github.com/YLCHUN)

## 贡献

欢迎提交 Issue 和 Pull Request 来帮助改进这个项目。

## 更新日志

### 0.0.1
- 初始版本发布
- 支持动态图片管理
- 支持视图主题回调
- 支持 iOS 12.0+

## 相关链接

- [GitHub 仓库](https://github.com/YLCHUN/Chouye)
- [CocoaPods 页面](https://cocoapods.org/pods/Chouye)
- [iOS 人机界面指南 - 深色模式](https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/dark-mode/)
