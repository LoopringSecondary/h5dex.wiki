


#### imTokenDEX V2
- auth：点击imtoken进行auth，点击loopr进行auth,或者输入adress进行auth，或者直接跳过auth
- orderConfirm：选择钱包进行签名授权：loopr/imtoken
- Dark Theme
- theme可配置
  - theme解决方案1：build 文件
  - theme解决方案2：动态的设置color
  - imtoken 和 tokenest 两套theme在一套代码里完成 @hou
- 做市商活动：激励早期交易者

#### imTokenDEX V1.1

- 关键操作
  - 下单：不稳定
  - 取消下单：不稳定
  - 授权：有问题，  没有 授权中 的装填
  - 转换：有问题，转换提交后就转换成功？而且没有页面跳转？跳转到 txs 页面
  - transaction模块显示 授权，转换等 tx ?
- 我的
  - 订单列表：取消订单，查看详情，进入市场三个选项

- 重点：首屏加载速度缓慢：移动4G网络下，电信网络和联通网络没问题 @hou
  - ✅文件大小： nginx gzip
  - ✅remove 无用的一些libs
  - remove antd (icon + spin) 或者只用其中一个组件
  - webpack 配置
  - 整站 cdn 加速 (国内CDN需要备案)
- 重点：下单后订单反馈 @hou
- 下单页优化 @hou
  - 加上法币价格：价格和价格助手
  - 下单页的深度的显示更加直接 
  - token页列表优化：加上授权信息？
- ✅自适应问题：320的屏幕会有各种问题 @hou
- ✅设置过期时间 ttl helper @du
- ✅下单时的各种 toast 提示，设置 mask false @du
- ✅签名并下单页增加 关闭按钮 @du
- imtoken 授权页的locales @du
- trade view 的charts @du
- ✅输入键盘的确认按钮的locales @li
- 顶部的进度条一直在加载 @li
- 任务页授权中bug @li @小露
文案
- convert帮助信息 
- 任务帮助和提示信息

## 其他
- 设置手续费？待定
- enable UX优化
- actions UX 优化
- UserCenter
  - fills filters 高优先级
  - orders filters 高优先级
  - switch wallet 低优先级
  - setting 低优先级
- order list 的优化：增加整个list的错误提示，增加单个order的错误提示？
- 小白用户对 授权 和 WETH的问题还是有很大的困惑
  - 授权：授权消耗油费，授权发送以太交易
  - 取消：取消订单不消耗与非


#### For Imtoken 

- convert优化 @hou
  - ✅输入内容后无法更改  输入未做限制，可以输入中文
  - ✅选择自定义 GAS后 拖动滚动条大概率误操作为返回上一页面（所有滑动条）
  - ✅点击输入框后，按其它任意区域会收回（iphone6 PLUS）
- ✅签名并下单，无法设置 @hou
  - 撮合费(手续费)
  - 订单有效期（交互）
- 发布Imtoken到新域名
- 发布imtoken之前的活动
- 用户协议 和 服务协议 @li @hou
- error code 和 用户提示 @wuxiaolu
- ✅order相关的notification @du
- ✅markets 搜索 @du @hou
- ✅❗️AmountHelper：slider 拖动 有问题 @du
- 自动化部署问题 https://www.npmjs.com/package/gh-pages
- ✅AmountHelper: 如果balance 为0 就隐藏balance @du
- ✅AmountHelper: balance 显示 对应的 token.left 数量 @du
- ✅markets 排序 @du
- ✅任务：todos list socket @li
- ✅任务：todos数量 @li
- ✅HelperOfTokenActions: 下单页隐藏掉买入按钮 + locales @li 
- ✅order detail 错误提示 @hou
- ✅order status 
- ✅usercenter @hou
- ✅notification 交互优化 @du
- ✅markets list 最后一行和 tabs 重叠 @hou
- ✅订单详情-查看详情-弹框不收回，遮罩层还能滑动 @hou

## Loopr-IOS 需求
- 授权相关问题
   - 应用间授权
   - 批量授权

## 其他需求
- ✅看起来像原生应用：
   - ✅用户的tap和click需要有反馈 
   - ✅默认所有的数据不能select
   - ✅不能放大缩小
## from tokenest

- ✅通知的消息加载慢
- ✅选择买入货币 点击“数量”后显示的货币单位内容需优化 









