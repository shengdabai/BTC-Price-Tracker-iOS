# BTC Price Tracker for iOS

这是一个比特币价格追踪器的 SwiftUI 原型。iOS 源码支持查看美元（USD）和人民币（CNY）报价、手动刷新，以及用最近的采样绘制价格曲线。仓库还提供了一个不联网的网页演示，不需要安装 Xcode。

## 先试网页演示

从 GitHub 下载并解压仓库，或克隆仓库。用浏览器打开根目录的 [`index.html`](index.html)，切换 USD/CNY，再点刷新，查看两种币种的界面和价格显示。

网页使用预设价格和模拟波动。图形与最高价、最低价、平均价也是演示内容，不从实际行情计算。网页不向 CoinGecko 请求数据。

## 查看 iOS 源码

[`Package.swift`](Package.swift) 声明 Swift tools 5.9、iOS 16 最低版本及一个可执行目标。仓库包含 Swift package 和 SwiftUI 源码，不包含 `.xcodeproj` 或 `.xcworkspace`。模拟器运行、真机签名和安装不在下列离线测试的验证范围内。

| 文件 | 从这里了解 |
| --- | --- |
| [`BTCPriceTrackerApp.swift`](BTCPriceTracker/BTCPriceTrackerApp.swift) | SwiftUI 应用入口 |
| [`ContentView.swift`](BTCPriceTracker/ContentView.swift) | 报价、刷新和错误提示 |
| [`BTCPriceService.swift`](BTCPriceTracker/BTCPriceService.swift) | 通过 CoinGecko 获取 USD/CNY 报价，最多保留 100 个内存采样点 |
| [`PriceChartView.swift`](BTCPriceTracker/PriceChartView.swift) | 用本次运行的采样绘制曲线和计算统计值 |

原生应用启动时取价，也支持手动刷新。定时器运行时每 30 秒发起轮询，不是实时行情推送。请求使用 CoinGecko 的公开报价接口，当前实现不附 API key；实际可用性取决于网络和服务端限制。内存中的采样不会保存为跨启动的历史记录。

## 离线验证

在仓库根目录运行网页逻辑测试。它用模拟 DOM 检查币种切换，不渲染网页：

```bash
node --test tests/web.test.cjs
```

在有 Apple Combine 和 Swift 工具链的 macOS 上，可将价格服务和测试驱动编译到临时目录。测试用 `URLProtocol` 返回模拟响应，覆盖正常报价、异常响应、请求失败、重叠刷新和历史记录上限：

```bash
test_dir="$(mktemp -d)" &&
  swiftc BTCPriceTracker/BTCPriceService.swift tests/main.swift -o "$test_dir/btc-service-tests" &&
  "$test_dir/btc-service-tests"
```

离线测试不验证 CoinGecko 的在线可用性。另有 [`test_api.swift`](test_api.swift) 会发出真实报价请求，不是离线测试。

本项目仅供学习和演示。显示的价格不构成投资建议。
