

#### 新发现的问题

- 首屏加载速度缓慢：移动4G网络下，电信网络和联通网络没问题
- 自适应问题：320的屏幕会有各种问题


#### For Imtoken 

- AmountHelper: 如果balance 为0 就隐藏balance @du
- AmountHelper: balance 显示 对应的 token.left 数量 @du
- AmountHelper：slider 拖动 在 ios 系统里有问题
- markets 排序 @du
- markets 搜索 @du
- 任务：todos list socket @li
- 任务：todos数量 @li
- HelperOfTokenActions: 下单页隐藏掉买入按钮 + locales @li 
- convert 优化 @hou
- order detail 错误提示 @hou
- usercenter @hou
- markets favorites 添加数量 @hou
- notification 交互优化 @hou
- markets list 最后一行和 tabs 重叠 @hou
- imtoken 和 tokenest 两套theme在一套代码里完成 @hou



## Dex 关键功能
- wallet 模块/dapp
- auth 模块
   - wallet dapp
   - 在应用外部的逻辑: 
      -authbyaddress
- theme 模块
   - dark theme
   - 不同的钱包调用不同的theme,引用
- 项目入口的请求和数据层的优化
- auth模块
  - 授权自动跳转
  - wallet的url都禁掉
- Notification
  - 封装一套统一的notification
- tickers
  - search 高优先级
  - sort 低优先级
- tokens
  - enable优化 高优先级
  - convert优化 高优先级
  - actions优化 高优先级
  - todos(Socket) 高优先级
- UserCenter
  - fills filters 高优先级
  - orders filters 高优先级
  - switch wallet 低优先级
  - setting 低优先级


## Loopr-IOS 需求
- 授权相关问题
   - 应用间授权
   - 批量授权


## 其他需求
- ✅看起来像原生应用：
   - ✅用户的tap和click需要有反馈 
   - ✅默认所有的数据不能select
   - ✅不能放大缩小






