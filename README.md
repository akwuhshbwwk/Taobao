# Taobao 项目说明文档
需要修改的地方
用了高德API进行定位，在mine.html文件下
13行<script type="text/javascript" src="https://webapi.amap.com/maps?v=2.0&key=Key&plugin=AMap.Geolocation,AMap.Geocoder&t=20251005"></script>其中key=Key，将Key改为注册的账户的Key
11行window._AMapSecurityConfig = { securityJsCode: '安全密钥' };
    其中将安全密钥改为你账户的安全密钥



本目录为简化版“淘宝”前端项目，包含登录/注册、首页、商品详情、我的淘宝（含购物车/收藏/浏览/订单/地址）、客服聊天等页面。项目以原生 HTML + 内联 JS 为主，使用 TailwindCSS（CDN）做样式，使用浏览器的 localStorage 存储数据（按用户隔离）。

## 全局数据与约定

- 用户信息键：`tbUsers`（对象映射，key 为手机号，value 为用户资料）
- 当前登录用户键：`currentUserId`（字符串，手机号）
- 所有与业务数据相关的键均按“用户隔离”，即：`<currentUserId>_<baseKey>`，未登录则使用 `guest_<baseKey>`。
  - 购物车：`<uid>_shoppingCart`
  - 收藏夹：`<uid>_favorites`
  - 浏览记录：`<uid>_browseHistory`
  - 订单列表：`<uid>_orders`
  - 详情页评论：`<uid>_userComments`
  - 评论点赞状态：`<uid>_commentLikes`
  - 评论回复：`<uid>_commentReplies`
  - 客服聊天记录：`<uid>_chatData`
  - 地址簿：`<uid>_addresses`

> 说明：登录/注册后会写入 `currentUserId`，各页面通过它来读写属于该用户的数据。

---

## 各文件说明（路径：`Test/Taobao/`）

### 1. `login.html`（登录 / 注册）
- 功能
  - 手机号+密码注册：校验手机号、验证码（模拟）、密码长度；保存到 `tbUsers`（映射对象）。
  - 登录：校验手机号/密码；成功后写入 `currentUserId` 并跳转首页。
- 存储
  - `tbUsers`：形如 `{ [phone]: { phone, password, name, avatar, registerTime } }`
  - `currentUserId`：当前登录手机号
- 其他
  - 兼容旧数据（`tb_users` 数组）迁移为映射结构。

### 2. `taobao.html`（首页）
- 功能
  - 顶部导航显示登录状态：未登录显示“请登录 / 免费注册”，登录后显示用户头像与昵称，并可“退出登录”。
  - 商品卡片点击：把商品的 `{image, title, price}` 存入 `selectedProduct` 并跳转 `detail.html`。
  - 收藏心形：切换收藏状态（已全局改为本地图片 `R.png` 展示）。
- 存储
  - `selectedProduct`：最近点击的商品，用于进入 `detail.html` 的展示。
- UI
  - 使用 Tailwind CSS。
  - 示例图片统一替换为 `R.png`（项目内本地图片）。

### 3. `detail.html`（商品详情）
- 功能
  - 展示从 `selectedProduct` 取到的商品主图、标题、价格。
  - 加入购物车：写入 `<uid>_shoppingCart`（同款同规格合并数量）。
  - 浏览记录：进入页面即写入 `<uid>_browseHistory`（去重、保留最多 10 条）。
  - 收藏：写入 `<uid>_favorites`。
  - “立即购买”：立即生成一笔订单（状态 `未收货`）写入 `<uid>_orders`；仅提示成功，不自动跳转。
  - 评论系统：
    - 新增评论存入 `<uid>_userComments`，和当前规格信息（颜色/尺码）。
    - 评论“有用”点赞状态存入 `<uid>_commentLikes`。
    - 评论回复存入 `<uid>_commentReplies`。
- 存储
  - 参见“全局数据与约定”。
- UI
  - 详情图、用户头像、评论图片统一替换为 `R.png`；视频的 poster 也使用 `R.png`（视频源仍用公网示例）。

### 4. `mine.html`（我的淘宝）
- 功能
  - 登录状态展示：头像、昵称、登录/退出、编辑昵称、头像上传。
  - 收藏夹、浏览记录、购物车、订单（收货记录）动态渲染，按 `<uid>_*` 数据读取。
  - 结算：将 `<uid>_shoppingCart` 生成订单并写入 `<uid>_orders`，清空购物车。
  - 地址管理：
    - 列表：从 `<uid>_addresses` 渲染，展示姓名、电话、省市区+详细地址，支持“设为默认/编辑/删除”。
    - 新增/编辑弹窗：`name/phone/region/detail/isDefault`，保存写入 `<uid>_addresses`。设为默认会清除其他默认。
    - 基于定位设置默认：定位成功后点击“设为默认收货地址”，把定位结果作为默认地址写入 `<uid>_addresses`。
- 存储
  - `<uid>_shoppingCart`、`<uid>_favorites`、`<uid>_browseHistory`、`<uid>_orders`、`<uid>_addresses`。
- 地图与定位
  - 集成高德地图 JS SDK（引用在头部，key/securityJsCode 由你替换为有效值）。
  - 通过 Geolocation + Geocoder 获取当前位置与地址文本。

### 5. `comment.html`（客服聊天界面）
- 功能
  - 支持联系人切换、发送文本/表情/图片/链接/语音（MediaRecorder）与“对方”自动回复。
  - 聊天记录按联系人分组，按用户隔离持久化到 `<uid>_chatData`。
- UI
  - 右侧商品与推荐图片替换为 `R.png`。

### 6. 其他文件
- `R.png`：项目统一用作本地展示图片（替代在线图片）。

---

## 登录与用户隔离说明
1. 注册或登录成功后，写入 `currentUserId = <phone>`。
2. 各页面通过 `currentUserId` 组装键名读写数据，如：
   - `localStorage.getItem(`${currentUserId}_shoppingCart`)`。
3. 未登录时使用 `guest_*` 键名，数据与登录用户互不干扰。

## 订单流转（示例）
- Detail 页“立即购买” → 向 `<uid>_orders` 写入一笔 `{ orderId, createdAt, status: '未收货', items: [...] }` 的订单。
- mine 页“结算” → 把 `<uid>_shoppingCart` 生成一笔订单（状态 `未收货`），并清空购物车。
- mine 页的“收货记录”区域从 `<uid>_orders` 读取并渲染。

## 本地运行
- 直接在浏览器中打开各 HTML 文件即可（需允许 localStorage）。
- 定位功能依赖 HTTPS 与浏览器权限；高德 SDK 需替换为你自己的 `key` 与 `securityJsCode`。

## 常见问题（FAQ）
- 看不到登录用户头像/昵称？
  - 确认已登录（`currentUserId` 已写入）；`tbUsers[currentUserId]` 中是否存在 `avatar/name`。
- 收藏/购物车/浏览/订单没有变化？
  - 检查是否在同一个用户下操作；guest 与已登录用户的数据互不影响。
- 评论/回复未显示？
  - 只会显示当前商品（由 `selectedProduct` 生成的 `id`）下的评论。
- 定位按钮无效？
  - 检查浏览器定位权限；确保高德 SDK `key` 与 `securityJsCode` 有效。

---

## 目录总览（简）
- `login.html`：登录与注册
- `taobao.html`：首页 + 登录状态导航 + 收藏
- `detail.html`：商品详情 + 收藏/购物车/浏览/下单 + 评论系统
- `mine.html`：我的淘宝 + 收藏/浏览/购物车/订单 + 地址管理 + 定位
- `comment.html`：客服聊天
- `R.png`：本地示例图片
