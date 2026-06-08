# 共享电单车用户端 Design System


## 0. Codex Machine Rules / 页面生成压缩规则

本章为 Codex 读取优化版规则摘要。  
读取优先级：

1. 先读本章
2. 再读 `14. Codex 页面生成规则`
3. 若仍有缺口，再回查对应组件章节

### 0.1 Scope

```md
project = shared-ebike-app
platform = mobile-app
base_width = 375
main_content_width = 343_or_351_by_component
safe_area_bottom = 34
rule = use_existing_figma_system_only
rule = do_not_introduce_generic_ui_kit
rule = do_not_invent_new_tokens
rule = unknown_items_must_be_marked_for_confirmation
```

### 0.2 Token Set

```md
color.brand.primary = #00B5D1
color.brand.gradient = #01B6D5 -> #00CAD9
color.text.primary = #1F1F1F
color.text.secondary = #4F4F4F
color.text.muted = #9F9F9F
color.surface.background = #FFFFFF
color.surface.soft = #F4F4F4
color.surface.subtle = #F7F7F7
color.surface.brandSoft = #E7FBFF
color.border.default = #D9D9D9
color.border.soft = #E5E5E5
color.functional.blue = #3377FF
color.status.warning = #FF9E08
color.status.error.price = #FF5860
color.status.error.support = #EB5C53
color.status.error.background = #FFF0F0
color.overlay.mask = #000000@0.5

spacing = 4,8,12,16,20,24,32
radius = 4,8,12,16,28,100

typography.display.hero = 34/Bold/42
typography.heading.h1 = 24/Bold/32
typography.heading.h2 = 20/Bold/28
typography.title.lg = 18/Medium/24
typography.body.primary = 14/Regular/24
typography.body.secondary = 14/Regular/22
typography.label.default = 12/Medium/20
typography.caption.default = 12/Regular/20
typography.price.primary = 20/Bold/28
typography.status.emphasis = 14/Medium/24
typography.button.primary = 18/Medium/24


### 0.3 Component Selection Order

```md
step_1 = choose_page_template
step_2 = choose_business_pattern
step_3 = choose_components
step_4 = choose_component_variants
step_5 = apply_tokens
step_6 = run_generation_checklist

priority = reuse_existing_component_before_creating_new_variant
priority = reuse_existing_variant_before_requesting_new_pattern
priority = map_business_need_to_existing_pattern_first
```

### 0.4 Required Components

```md
navigation = top-bar.page-header, top-bar.profile-header, tab.coupon-navigation
buttons = button.primary.default, button.primary.disabled, button.secondary.default, button.pill.filter, button.payment.apply, button.payment.pay-now
bottom_action_bar = bottomActionBar.primary.default, bottomActionBar.scan.default, bottomActionBar.scan.disabled, bottomActionBar.promotionRed.default, bottomActionBar.recommendation.default, bottomActionBar.disabled.default, bottomActionBar.dual.default, bottomActionBar.dual.dialog, bottomActionBar.triple.default, bottomActionBar.hintText.default, bottomActionBar.safeArea.ios
lists = list-item.status.default, list-item.chevron.default
cards = card.trip-summary.default, coupon-card.*, card.coupons.default
map = map.vehicle-pin.default, map.vehicle-pin.selected, map.current-location, map.target-pin, map.floating-controls.default, map.legend.parking-zone, map.warning.restricted
bottom_sheets = bottom-sheet.vehicle-detail.default, bottom-sheet.benefit
dialogs = dialog.warning.default, dialog.confirm.default
feedback = toast.inline-notice.*, feedback.status-notice.*
payment = payment.cta.pay-now.default, price.summary.default
empty_error = empty-state.*, error-state.warning.default, error-state.restricted.default
profile = profile.header.default, profile.header.unverified, profile.coupon-entry.default, profile.list.default
```

### 0.5 Bottom Action Bar Hard Rules

```md
bottom_action_bar.max_buttons = 3
bottom_action_bar.single_primary_width = 343
bottom_action_bar.height = 52
bottom_action_bar.side_padding = 16
bottom_action_bar.icon_size = 22
bottom_action_bar.icon_gap = 9
bottom_action_bar.hint_text = optional
bottom_action_bar.safe_area = required_when_fixed_to_bottom

if action == scan_use_vehicle => use bottomActionBar.scan.default
if action == normal_confirm_or_continue_or_submit => use bottomActionBar.primary.default
if action == purchase_ride_card_or_coupon_or_package_or_campaign_benefit => use bottomActionBar.promotionRed.default
if action == recommendation_entry => use bottomActionBar.recommendation.default
if action == disabled_by_permission_or_location_or_network_or_availability => use bottomActionBar.disabled.default
if actions == primary_plus_secondary => use bottomActionBar.dual.default
if context == bottom_dialog && actions == primary_plus_secondary => use bottomActionBar.dual.dialog
if actions_count == 3 && context == bottom_function_group => use bottomActionBar.triple.default

forbidden.red_button = scan_use_vehicle
forbidden.red_button = normal_confirm
forbidden.red_button = return_bike_confirm
forbidden.red_button = exception_confirm
forbidden.red_button = normal_payment_confirm
forbidden.red_button = permission_confirm
forbidden.red_button = view_details

hint_text.show_when = service_area_restricted
hint_text.show_when = current_area_unavailable
hint_text.show_when = location_failed
hint_text.show_when = permission_not_enabled
hint_text.show_when = network_error
hint_text.show_when = no_vehicle_available
hint_text.show_when = purchase_effective_rule
hint_text.show_when = operation_limitation
hint_text.show_when = risk_warning

hint_text.hide_when = scan_use_vehicle
hint_text.hide_when = normal_confirm
hint_text.hide_when = view_details
hint_text.hide_when = back_home
hint_text.hide_when = no_extra_restriction

hint_text.rule = must_not_repeat_button_label
```

### 0.6 Page Structure Rules

```md
map_page.structure = map_layer > pins > floating_controls > warning_layer > bottom_sheet_or_bottom_action_bar
payment_page.structure = top_bar > trip_summary > coupon_section > price_summary > payment_cta
profile_page.structure = profile_header > coupon_entry > function_list
empty_page.structure = top_bar_optional > empty_state > optional_action
dialog_page.structure = mask > dialog_shell > title > body > actions
```

### 0.7 Component Usage Rules

```md
rule = only_one_highest_priority_primary_cta_per_action_layer
rule = do_not_use_pill_buttons_for_payment_or_high_risk_confirm
rule = risk_feedback_must_include_reason_and_next_action
rule = price_information_must_be_more_salient_than_supporting_copy
rule = map_warning_must_not_share_same_visual_weight_as_regular_info
rule = empty_state_must_match_exact_business_semantics
rule = do_not_use_page_screenshot_as_component
rule = business_patterns_must_be_composed_from_components
```

### 0.8 Fallback Rules

```md
if token_missing => do_not_invent_new_value
if component_variant_missing => reuse_nearest_existing_variant_and_mark_needs_confirmation
if pattern_missing => reuse_nearest_existing_pattern_and_mark_needs_confirmation
if shadow_value_needed => reuse_existing visual hierarchy only; mark shadow values need figma confirmation
if font_family_needed => follow current figma font language; mark exact family need figma confirmation
```

### 0.9 Generation Checklist

```md
check = used_only_documented_tokens
check = used_only_existing_component_families
check = selected_correct_page_template
check = selected_correct_business_pattern
check = only_one_primary_cta_in_same_action_layer
check = bottom_action_bar_variant_is_correct
check = red_button_used_only_for_marketing_conversion
check = scan_action_uses_scan_bar
check = disabled_action_uses_disabled_bar
check = recommendation_action_uses_recommendation_bar
check = hint_text_is_conditional_not_forced
check = bottom_action_bar_button_count_lte_3
check = dialog_dual_action_used_only_in_bottom_dialog_context
check = triple_function_bar_used_only_when_exactly_3_bottom_functions_needed
check = safe_area_retained
check = payment_information_hierarchy_is_clear
check = risk_state_contains_reason_plus_next_action
check = empty_state_semantics_match_business_case
check = all_unknowns_marked_for_confirmation
```

### 0.10 Output Contract

```md
codex_output.must_follow = this_document
codex_output.must_not_introduce = new_color
codex_output.must_not_introduce = new_radius
codex_output.must_not_introduce = new_spacing_scale
codex_output.must_not_introduce = generic_ui_kit_pattern
codex_output.must_flag = all_unconfirmed_items
```


## 1. 文档信息

- 文档名称：`shared-ebike-design-system.md`
- 版本号：`v0.1`
- 来源 Figma 节点：`共享用户端 组件化测试 / Design System / Component Library / 150:12382`
- 适用项目：共享电单车用户端 App
- 适用端：移动端 App，当前规范以 `375px` 宽度设计基线为主
- 适用页面：地图首页、选车、骑行中、待支付、卡券、个人中心、弹窗、底部面板、空状态与异常反馈场景
- 使用对象：产品设计、UI 设计、前端开发、Design System 维护者、Codex 页面生成流程
- 更新时间：`2026-05-27`
- 文档目标：
  - 作为后续页面迭代时 Codex 的唯一设计规范输入
  - 为设计、开发、AI 生成提供统一 token、组件、规则与禁用项
  - 约束新页面必须复用当前项目真实设计语言，不得引入通用 UI Kit 风格替代

---

## 2. Design Principles / 设计原则

### 地图场景优先

- 说明：本产品的主入口和核心路径围绕地图展开，地图不只是背景，而是选车、定位、风险反馈和操作入口的主舞台。
- 使用场景：地图首页、选车、停车点查找、运营区与禁停区提示、当前位置确认。
- 对应组件：`map.vehicle-pin.*`、`map.current-location`、`map.floating-controls.*`、`map.legend.*`、`map.warning.*`
- 页面生成要求：地图类页面必须优先建立地图层、点位层、悬浮操作层、提示层、底部操作层的层级关系。
- 禁止事项：不要把地图页面做成普通信息流页面；不要让地图提示和主操作按钮争抢视觉中心。

### 核心操作突出

- 说明：每个页面都应存在清晰主路径，主按钮承担唯一最高优先级操作。
- 使用场景：扫码用车、确认用车、立即支付、结束用车、查看详情。
- 对应组件：`button.primary.*`、`button.payment.*`、`bottomActionBar.primary.default`、`bottomActionBar.scan.default`
- 页面生成要求：同一操作层级中只保留一个强主按钮；次级动作退到次按钮、列表项或弹窗次级按钮。
- 禁止事项：不要并列两个同强度主 CTA；不要把说明性操作做成主按钮。

### 状态反馈清晰

- 说明：异常、限制、提醒、禁用、支付待完成等状态必须在颜色、文案、位置上形成稳定反馈。
- 使用场景：待支付、运营区外、禁停区、定位失败、无网络、无可用车辆。
- 对应组件：`toast.inline-notice.*`、`feedback.status-notice.*`、`error-state.*`、`button.primary.disabled`
- 页面生成要求：状态反馈必须同时回答“发生了什么”和“下一步怎么做”。
- 禁止事项：不要只提示结果不提示原因；不要让异常反馈和普通提示长得一样。

### 高风险操作明确

- 说明：还车、区域限制、权限缺失、规则确认等高风险动作需要独立视觉与结构处理。
- 使用场景：运营区外还车、规则确认、服务费说明、风险区反馈。
- 对应组件：`dialog.warning.*`、`dialog.confirm.*`、`map.warning.restricted`、`bottom-sheet.vehicle-detail`
- 页面生成要求：高风险操作应优先使用弹窗、提示层或明确按钮分层，而不是藏在普通列表或弱提示中。
- 禁止事项：不要用普通说明文案承载高风险确认；不要省略行动建议。

### 费用信息强感知

- 说明：价格、抵扣、实付、剩余次数等费用信息必须具备明确视觉层级。
- 使用场景：待支付页、行程摘要、卡券抵扣、价格确认。
- 对应组件：`price.summary.*`、`payment.discount-hint.*`、`button.payment.pay-now`、`card.trip-summary`
- 页面生成要求：总价、优惠、说明三层信息必须可区分，金额信息不得被辅助说明淹没。
- 禁止事项：不要把优惠说明写进总价字段；不要让金额和动作割裂。

### 组件复用优先

- 说明：设计规范主体必须是组件、组合模式和模板，而不是页面截图。
- 使用场景：按钮、卡片、地图控件、弹窗、底部面板、空状态。
- 对应组件：本设计系统全部 token 与组件章节
- 页面生成要求：新页面生成时优先选取现有组件与变体，不得重新发明同类样式。
- 禁止事项：不要把整页缩略图当组件库；不要为单一页面临时造新视觉体系。

### 移动端单手操作友好

- 说明：底部操作、浮层按钮、页面导航、核心 CTA 需要符合移动端单手触达逻辑。
- 使用场景：底部操作栏、底部面板、地图悬浮操作、支付确认。
- 对应组件：`bottomActionBar.*`、`map.floating-controls.*`、`bottom-sheet.*`
- 页面生成要求：高频主操作优先落底；悬浮控件保持右侧可触达堆叠；按钮高度维持当前体系。
- 禁止事项：不要把高频操作放到难触达顶部；不要压缩按钮高度到不可点击。

### 页面结构一致性

- 说明：相近业务页面应共享同样的页面骨架、组件排序和反馈逻辑。
- 使用场景：支付页、卡券页、个人中心、地图页、弹窗页。
- 对应组件：`top-bar.*`、`list-item.*`、`coupon-card.*`、`bottom-sheet.*`
- 页面生成要求：结构优先稳定，再做业务内容替换；同类页面优先复用同类模板。
- 禁止事项：不要因单次需求打破页面骨架；不要同业务不同页面使用完全不同的信息组织方式。

---

## 3. Design Tokens 总览

本设计系统当前已从 Figma 节点中识别出以下 token 层级：

- `Color Tokens`
  - 已确认品牌色、文本色、背景色、描边色、功能色、状态色、遮罩色
- `Typography Tokens`
  - 已确认展示、标题、正文、标签、说明、价格、状态、按钮文案层级
- `Spacing Tokens`
  - 已确认 `4 / 8 / 12 / 16 / 20 / 24 / 32`
- `Radius Tokens`
  - 已确认 `4 / 8 / 12 / 16 / 28 `
- `Shadow / Elevation Tokens`
  - 已确认存在 `card / floating / dialog / bottomSheet` 四类层级

### Token 使用总规则

- 所有新页面必须优先使用已确认 token，不得新增游离颜色、字号、圆角和阴影。
- 如果业务需求无法落入现有 token，先标记为“需确认”，不得直接写死新值。
- 价格、风险、禁停、营销转化等业务语义必须严格绑定到当前 token 语义，不得混用。

- 全局字体 family 的正式写法需在 Figma 中确认

---

## 4. Color System

### 3.1 使用原则

- 颜色必须服务于业务语义，而不是纯视觉装饰。
- 品牌主色与品牌渐变承担主操作识别。
- 风险、异常、价格、地图区块颜色必须严格遵守当前语义，不得重定义。
- 红色营销按钮不属于通用主色，只能用于营销转化场景。

### 3.2 Color Tokens

#### `color.brand.primary`

- 色值：`#00B5D1`
- 中文名称：品牌主蓝绿
- 使用场景：
  - 首页 CTA
  - 主操作按钮的核心品牌色语义
  - 链接强调
  - 次级强调文字
- 禁止场景：
  - 不用于大面积整页背景
  - 不用于禁用态按钮
  - 不用于高风险错误语义

#### `color.brand.gradient`

- 色值：`#01B6D5 → #00CAD9`
- 中文名称：品牌渐变色
- 使用场景：
  - 主按钮背景
  - 底部主 CTA
  - 扫码用车按钮
  - 支付类主操作按钮
- 禁止场景：
  - 不用于普通文本
  - 不用于卡片大面积背景
  - 不用于次级按钮和禁用态

#### `color.text.primary`

- 色值：`#1F1F1F`
- 中文名称：正文主文字
- 使用场景：
  - 标题
  - 主要信息
  - 强调信息
  - 规则标题
- 禁止场景：
  - 不用于弱化说明
  - 不用于禁用态说明文案

#### `color.text.secondary`

- 色值：`#4F4F4F`
- 中文名称：正文次级文字
- 使用场景：
  - 辅助说明
  - 次级数据
  - 结构性正文补充
- 禁止场景：
  - 不用于主标题
  - 不用于需要强强调的金额和状态

#### `color.text.muted`

- 色值：`#9F9F9F`
- 中文名称：弱化文字
- 使用场景：
  - 占位
  - 失效
  - 轻提示文案
  - Bottom Action Bar Hint Text
- 禁止场景：
  - 不用于主操作文案
  - 不用于重要风险提示标题

#### `color.surface.background`

- 色值：`#FFFFFF`
- 中文名称：基础背景
- 使用场景：
  - 页面背景
  - 卡片底
  - 弹窗主体
- 禁止场景：
  - 不用于需要语义色区分的状态块

#### `color.surface.soft`

- 色值：`#F4F4F4`
- 中文名称：柔和背景
- 使用场景：
  - 分区背景
  - disabled 背景
- 禁止场景：
  - 不用于主 CTA 背景
  - 不用于高对比重点信息块

#### `color.surface.subtle`

- 色值：`#F7F7F7`
- 中文名称：浅层背景
- 使用场景：
  - 容器衬底
  - 板块底色
- 禁止场景：
  - 不用于强调型组件

#### `color.surface.brandSoft`

- 色值：`#E7FBFF`
- 中文名称：品牌浅底
- 使用场景：
  - 次按钮
  - 筛选中态
  - 推荐入口按钮
  - 浅蓝功能块
- 禁止场景：
  - 不用于主按钮
  - 不用于错误或风险反馈背景

#### `color.border.default`

- 色值：`#D9D9D9`
- 中文名称：标准描边
- 使用场景：
  - 卡片边框
  - 输入边框
  - 常规容器边界
- 禁止场景：
  - 不用于高风险强调边框

#### `color.border.soft`

- 色值：`#E5E5E5`
- 中文名称：弱描边
- 使用场景：
  - 分割线
  - 次级边界
- 禁止场景：
  - 不用于主边框强调

#### `color.functional.blue`

- 色值：`#3377FF`
- 中文名称：地图功能蓝
- 使用场景：
  - 地图停车区
  - 位置语义
  - 地图功能态
- 禁止场景：
  - 不用于全局主按钮
  - 不用于营销转化 CTA

#### `color.status.warning`

- 色值：`#FF9E08`
- 中文名称：警告橙
- 使用场景：
  - 待支付
  - 风险提示
  - 注意说明
- 禁止场景：
  - 不用于成功态
  - 不用于普通正文高亮

#### `color.status.error/price`

- 色值：`#FF5860`
- 中文名称：错误红 / 价格红
- 使用场景：
  - 失败
  - 禁止
  - 异常
  - 价格强调
- 禁止场景：
  - 不用于普通确认按钮
  - 不用于非异常普通提示

#### `color.status.errorSupport`

- 色值：`#EB5C53`
- 中文名称：错误辅助红
- 使用场景：
  - 禁停
  - 地图风险区
- 禁止场景：
  - 不用于普通价格信息
  - 不用于常规按钮主色

#### `color.status.errorBackground`

- 色值：`#FFF0F0`
- 中文名称：错误红背景
- 使用场景：
  - 失败提示背景
  - 异常提示背景
  - 风险反馈容器弱底色
- 禁止场景：
  - 不用于主按钮背景
  - 不用于普通页面大面积背景
  - 不用于成功态或中性信息块

#### `color.overlay.mask`

- 色值：`#000000 @ 50%`
- 中文名称：遮罩
- 使用场景：
  - 弹窗蒙层
  - 强制聚焦层
- 禁止场景：
  - 不用于普通卡片阴影
  - 不用于页面常规背景

### 3.3 颜色使用限制

- 红色营销按钮语义需单独处理，不等同于品牌主色。
- Bottom Action Bar 中红色按钮只允许用于购买骑行卡、优惠券、套餐、活动权益开通等营销转化场景。
- 新页面生成时，颜色应优先匹配当前 token 名称，而不是只匹配数值。

---

## 5. Typography System

### 4.1 使用原则

- 字体层级必须服务于信息层级，不得只凭视觉偏好放大或加粗。
- 金额、状态、按钮文案均有独立语义，不得与普通标题混用。
- 正文与说明文案优先保持稳定阅读节奏，避免无规则字号漂移。
- 当前规范板已确认字号、字重、行高体系；全局字体 family 仍需在 Figma 中确认。

### 4.2 Typography Tokens

#### `typography.display.hero`

- 样式值：`34 / Bold / 42`
- 示例文案：`Shared E-bike App`
- 使用场景：
  - 封面
  - 核心系统标题
- 禁止场景：
  - 不用于业务页面日常标题
  - 不用于按钮和卡片正文

#### `typography.heading.h1`

- 样式值：`24 / Bold / 32`
- 示例文案：`设计系统章节标题`
- 使用场景：
  - 章节标题
  - 大模块标题
- 禁止场景：
  - 不用于价格信息
  - 不用于普通列表标题

#### `typography.heading.h2`

- 样式值：`20 / Bold / 28`
- 示例文案：`确认结束用车`
- 使用场景：
  - 卡片组标题
  - 弹窗主标题
- 禁止场景：
  - 不用于普通说明文案
  - 不用于标签和 pill

#### `typography.title.lg`

- 样式值：`18 / Medium / 24`
- 示例文案：`立即支付`
- 使用场景：
  - 主要卡片信息
  - CTA 文案
- 禁止场景：
  - 不用于长段正文
  - 不用于弱提示说明

#### `typography.body.primary`

- 样式值：`14 / Regular / 24`
- 示例文案：`骑行时按交规行驶，注意安全。`
- 使用场景：
  - 正文说明
  - 地图说明
  - 列表信息
- 禁止场景：
  - 不用于价格主展示
  - 不用于主标题

#### `typography.body.secondary`

- 样式值：`14 / Regular / 22`
- 示例文案：`请确认目的地是否在运营区内。`
- 使用场景：
  - 辅助信息
  - 业务描述
- 禁止场景：
  - 不用于按钮主文案
  - 不用于高优先级状态标题

#### `typography.label.default`

- 样式值：`12 / Medium / 20`
- 示例文案：`停车区`
- 使用场景：
  - 标签
  - Tab
  - 小状态
- 禁止场景：
  - 不用于长正文
  - 不用于价格主表达

#### `typography.caption.default`

- 样式值：`12 / Regular / 20`
- 示例文案：`查看规则`
- 使用场景：
  - 弱化说明
  - 提示
  - 补充信息
- 禁止场景：
  - 不用于主按钮
  - 不用于高风险确认标题

#### `typography.price.primary`

- 样式值：`20 / Bold / 28`
- 示例文案：`¥ 6.50`
- 使用场景：
  - 支付金额
  - 优惠金额
  - 费用合计
- 禁止场景：
  - 不用于普通标题
  - 不用于标签和列表项标题

#### `typography.status.emphasis`

- 样式值：`14 / Medium / 24`
- 示例文案：`您有一笔订单待支付`
- 使用场景：
  - 状态主提示
  - 业务反馈
- 禁止场景：
  - 不用于长段规则说明
  - 不用于普通正文段落

#### `typography.button.primary`

- 样式值：`18 / Medium / 24`
- 示例文案：`确认支付`
- 使用场景：
  - 主按钮
  - 底部 CTA
- 禁止场景：
  - 不用于辅助标签
  - 不用于弱化说明

### 4.3 字体家族说明

- 当前规范中明确写到的按钮文字样式为 `PingFang SC Medium / 18 / 24`
- 但全局 typography 章节未明确写出统一字体 family
- 结论：
  - 正式文档中暂记为：`字体 family 需在 Figma 中确认`
  - Codex 生成页面时，默认应沿用当前 Figma 页面已有字体语言，不得擅自替换为通用系统字体方案

---

## 6. Spacing System

### 5.1 Spacing Tokens

#### `spacing.4`

- 数值：`4px`
- 使用场景：
  - 图标与文字最小间距
- 禁止场景：
  - 不用于主模块外边距

#### `spacing.8`

- 数值：`8px`
- 使用场景：
  - 列表内部微间距
- 禁止场景：
  - 不用于大模块间距

#### `spacing.12`

- 数值：`12px`
- 使用场景：
  - 页面左右边距
  - 小模块内边距
- 禁止场景：
  - 不用于大块内容留白主节奏

#### `spacing.16`

- 数值：`16px`
- 使用场景：
  - 卡片内边距
  - 主内容边距
  - Bottom Action Bar 左右边距
- 禁止场景：
  - 不用于超紧凑 icon 文距

#### `spacing.20`

- 数值：`20px`
- 使用场景：
  - 模块内部呼吸空间
- 禁止场景：
  - 不用于页面最外层大节奏

#### `spacing.24`

- 数值：`24px`
- 使用场景：
  - 模块间距
  - section 子块间距
- 禁止场景：
  - 不用于微型组件内部最小间距

#### `spacing.32`

- 数值：`32px`
- 使用场景：
  - 大模块留白
  - 页面节奏分隔
- 禁止场景：
  - 不用于普通列表项内部

### 5.2 页面生成约束

- 地图页、支付页、个人中心等主内容建议优先复用 `12 / 16 / 24 / 32` 四级主节奏。
- 新页面若使用底部主按钮区，应优先遵循：
  - 画布宽度 `375`
  - 左右边距 `16`
  - 主按钮宽 `343`
- 不得为单个页面临时引入新的间距档位。

---

## 7. Radius System

### 6.1 Radius Tokens

#### `radius.xs`

- 数值：`4px`
- 使用场景：
  - 小标签
  - 辅助元素
- 禁止场景：
  - 不用于主按钮
  - 不用于大卡片和弹窗

#### `radius.sm`

- 数值：`8px`
- 使用场景：
  - 搜索条
  - 浮动按钮
  - 轻量卡片
- 禁止场景：
  - 不用于底部胶囊主按钮

#### `radius.md`

- 数值：`12px`
- 使用场景：
  - 卡片
  - 业务信息块
- 禁止场景：
  - 不用于标签类小组件

#### `radius.lg`

- 数值：`16px`
- 使用场景：
  - 大卡片
  - 弹窗容器
- 禁止场景：
  - 不用于极轻量状态标签

#### `radius.xl`

- 数值：`28px`
- 使用场景：
  - 底部胶囊按钮
  - 主 CTA 胶囊形态
- 禁止场景：
  - 不用于普通矩形卡片

#### `radius.pill`

- 数值：`100px`
- 使用场景：
  - CTA / Pill / Tab 胶囊态
  - Home Indicator
- 禁止场景：
  - 不用于常规信息卡片边角

### 6.2 Radius 使用总规则

- CTA、Tab、Pill 优先使用胶囊逻辑。
- 卡片、弹窗、底部面板优先使用中大圆角。
- 不得在同一业务层级混用多个相近圆角值造成视觉漂移。

---

## 8. Shadow / Elevation System

### 7.1 当前已确认层级名称

#### `elevation.card`

- 参数：在 需Figma 中确认
- 使用场景：
  - 信息卡片
  - 数据卡
  - 列表卡片
- 禁止场景：
  - 不用于弹窗蒙层
  - 不用于地图风险提示大面积遮罩

#### `elevation.floating`

- 参数：需在 Figma 中确认
- 使用场景：
  - 定位按钮
  - 刷新按钮
  - 个人中心等悬浮按钮
- 禁止场景：
  - 不用于普通列表项

#### `elevation.dialog`

- 参数：需在 Figma 中确认
- 使用场景：
  - 模态确认弹窗
- 禁止场景：
  - 不用于卡片日常层级

#### `elevation.bottomSheet`

- 参数：需在 Figma 中确认
- 使用场景：
  - 底部业务面板
  - 车辆详情面板
  - 支付面板
- 禁止场景：
  - 不用于普通按钮

### 7.2 层级使用总规则

- 悬浮控件层级应高于地图内容，低于弹窗和强遮罩。
- Dialog 层级必须配合 `color.overlay.mask` 使用，不得裸浮。
- Bottom Sheet 应通过大圆角与层级阴影识别为独立业务面板。

---

## 9. Icon System

### 8.1 总规则

- 当前项目优先使用线性图标。
- 常规尺寸为 `24 / 16 / 14`。
- `Vehicle` 类当前明确为 `16` 级。
- 点击热区不少于 `40`。

### 8.2 分类规则

#### Navigation

- 使用场景：
  - 返回
  - 页面跳转
  - 顶部导航操作
- 禁止场景：
  - 不作为风险状态图标主表达

#### Action

- 使用场景：
  - 刷新
  - 客服
  - 功能入口
- 禁止场景：
  - 不承担业务状态本身

#### Status

- 使用场景：
  - 风险提示
  - 状态提醒
- 禁止场景：
  - 不作为主导航图标

#### Map

- 使用场景：
  - 定位
  - 地图操作
  - 停车区、当前位置相关图形
- 禁止场景：
  - 不用于支付和账户主语义

#### Vehicle

- 使用场景：
  - 车辆识别
  - 车型、车辆信息说明
- 禁止场景：
  - 不作为通用动作图标

#### Payment

- 使用场景：
  - 支付
  - 费用
  - 抵扣
- 禁止场景：
  - 不用于地图控件图标

#### Account

- 使用场景：
  - 个人中心
  - 账户相关操作
- 禁止场景：
  - 不用于高频地图操作入口

### 8.3 当前缺口

- 当前规范板中图标分类与尺寸规则已存在
- 但具体图标清单、命名映射、异常态图标差异规则仍需在 Figma 中确认

---

## 10. Component System

本章用于定义当前共享电单车用户端的全部可复用组件，不再允许使用完整页面截图代替组件规范。

组件系统的写作目标：

- 明确组件名称、子元素、使用场景、变体、规格参数、命名建议
- 为 Codex 页面生成提供可直接选型的组件依据
- 保证新页面优先复用现有组件，而不是重新绘制相似结构

本章后续应至少包含以下子系统：

- Button Components
- Bottom Action Bar Components
- Tag & Badge Components
- Form Components
- Navigation Components
- List Components
- Card Components
- Map Components
- Bottom Sheet Components
- Dialog Components
- Toast / Feedback Components
- Price & Payment Components
- Empty & Error Components
- Profile Components

### Component System 总规则

- 组件优先复用已有命名结构，不得重新发明视觉壳。
- 组件生成时优先选择最接近的现有变体，不得因为业务文案变化就创建新样式。
- 页面模板和业务组合模式只能由组件拼装，不得反向拿页面截图当组件。
- 如果现有组件缺少变体，应标记“需补充变体”，而不是直接创建新视觉风格。

### 9.1 Button Components

#### `button.primary.default`

- 子元素：
  - 按钮容器
  - 主文案
- 使用场景：
  - 普通确认
  - 继续
  - 提交
  - 查看详情
- 变体：
  - `button.primary.default`
  - `button.primary.disabled`
- 规格参数：
  - 高度：`52`
  - 主 CTA 宽度：`343`
  - 圆角：`28`
  - 文案：`typography.button.primary`
  - 背景：品牌渐变
- 禁止事项：
  - 不与另一个同权重主按钮并列
  - 不用于营销购买红色按钮场景

#### `button.secondary.default`

- 子元素：
  - 次级容器
  - 文案
- 使用场景：
  - 返回
  - 次级确认
  - 辅助行动
- 变体：
  - `button.secondary.default`
- 规格参数：
  - 高度：`52`
  - 与主按钮保持同一垂直节奏
  - 使用浅蓝底或弱化底
- 禁止事项：
  - 不承担唯一主操作
  - 不替代禁用态

#### `button.primary.disabled`

- 子元素：
  - 灰底容器
  - 弱化按钮文案
- 使用场景：
  - 权限缺失
  - 定位失败
  - 网络异常
  - 操作条件不满足
- 变体：
  - 当前仅确认禁用态主按钮
- 规格参数：
  - 高度：`52`
  - 使用 `color.surface.soft` 与弱化文字
- 禁止事项：
  - 不承载可点击操作
  - 不使用品牌色伪装成可点击

#### `button.pill.filter`

- 子元素：
  - 胶囊容器
  - 标签文案
  - 可选前置图标
- 使用场景：
  - 地图筛选
  - 轻量状态入口
- 变体：
  - `filter`
  - `icon-pill`
- 规格参数：
  - 高度：`28-32`
  - 圆角：`28 / 100`
  - 左右内边距：`12-16`
- 禁止事项：
  - 不用于支付、还车、确认等强动作

#### `button.payment.apply`

- 子元素：
  - 按钮容器
  - 确认文案
- 使用场景：
  - 确认用券
- 变体：
  - `apply`
- 规格参数：
  - 高度：`52`
  - 宽度：`343`
- 禁止事项：
  - 不与支付主按钮形成多个同强度 CTA

#### `button.payment.pay-now`

- 子元素：
  - 按钮容器
  - 动作文案
  - 金额信息
- 使用场景：
  - 立即支付
- 变体：
  - `pay-now`
  - `amount-inline`
- 规格参数：
  - 高度：`52`
  - 宽度：`343`
  - 金额与动作文案同层展示
- 禁止事项：
  - 不把金额拆到按钮外

### 9.2 Bottom Action Bar Components

Bottom Action Bar 是当前设计系统的强约束组件，所有带底部固定主操作的页面必须优先从本节选型。

#### 核心规格

- 设计画布：`375`
- 左右边距：`16`
- 单按钮宽度：`343`
- 按钮高度：`52`
- 按钮圆角：`26 / 28`
- 按钮文字：`PingFang SC Medium / 18 / 24`
- 图标尺寸：`22`
- 图标文字间距：`9`
- Hint Text：`14px Regular / #9F9F9F`
- Safe Area：`34`
- Home Indicator：`134 × 5`
- 规则：底部 bar 最多展示 `3` 个按钮

#### `bottomActionBar.primary.default`

- 使用场景：
  - 普通确认
  - 继续
  - 提交
  - 查看详情
- 变体：
  - `default`
- 禁止事项：
  - 不用于营销购买场景
  - 不用于禁用态伪装

#### `bottomActionBar.scan.default`

- 使用场景：
  - 首页扫码用车
  - 开锁入口
  - 骑行开始入口
- 变体：
  - `default`
  - `disabled`
- 禁止事项：
  - 不用于普通确认
  - 不用于购买场景

#### `bottomActionBar.promotionRed.default`

- 使用场景：
  - 购买骑行卡
  - 购买优惠券
  - 购买套餐
  - 活动权益开通
  - 限时优惠转化
- 变体：
  - `default`
- 禁止事项：
  - 禁止用于扫码用车
  - 禁止用于普通确认
  - 禁止用于还车确认
  - 禁止用于异常确认
  - 禁止用于常规支付确认
  - 禁止用于权限确认
  - 禁止用于查看详情

#### `bottomActionBar.recommendation.default`

- 使用场景：
  - 推荐附近车辆
  - 推荐可用车辆
  - 推荐跳转入口
- 变体：
  - `default`
- 禁止事项：
  - 不作为主确认按钮
  - 不作为购买按钮
  - 不作为危险操作按钮

#### `bottomActionBar.disabled.default`

- 使用场景：
  - 服务区外
  - 定位失败
  - 权限缺失
  - 网络异常
  - 当前无可用车辆
- 变体：
  - `default`
- 禁止事项：
  - 不承载可点击操作
  - 不允许使用品牌主色伪装为可点击

#### `bottomActionBar.dual.default`

- 使用场景：
  - 同时存在主操作和次操作
  - 返回 + 提交
  - 稍后 + 立即处理
- 变体：
  - `default`
- 禁止事项：
  - 页面只有一个明确主操作时不要使用
  - 不允许两个按钮视觉权重相同

#### `bottomActionBar.dual.dialog`

- 使用场景：
  - 底部弹窗中的主次按钮
  - 取消 + 确认
  - 风险确认主次操作
- 变体：
  - `dialog`
- 规格参数：
  - 双按钮等宽：`166 / 166`
  - 间距：`11`
- 禁止事项：
  - 不用于普通页面唯一主操作
  - 不用于三功能入口

#### `bottomActionBar.triple.default`

- 使用场景：
  - 底部需要 `3` 个功能按钮的场景
  - 多入口并列操作
- 变体：
  - `triple`
- 规格参数：
  - 三按钮：`107 × 3`
  - 允许带 Hint Text
- 禁止事项：
  - 不允许扩展到 `4` 个及以上按钮
  - 不用于单主操作页面

#### Hint Text 规则

- 必须显示 Hint Text 的场景：
  - 服务区外禁止用车
  - 当前区域不可用
  - 定位失败
  - 权限未开启
  - 网络异常
  - 当前无可用车辆
  - 购买后生效说明
  - 操作限制说明
  - 风险提示
- 不需要显示 Hint Text 的场景：
  - 扫码用车
  - 普通确认
  - 查看详情
  - 返回首页
  - 页面无额外限制说明时
- 规则：
  - Hint Text 不是固定必选项
  - Hint Text 不能重复按钮文案

### 9.3 Tag & Badge Components

#### `tag.filter-pill`

- 使用场景：
  - 地图筛选
  - 轻量功能入口
- 变体：
  - `active`
  - `default`
  - `icon-pill`
- 禁止事项：
  - 不作为主操作按钮

#### `badge.coupon`

- 子元素：
  - 标签底形
  - 标签文案
  - 可选状态图标或角标
- 使用场景：
  - 优惠券标签
  - 生效状态
  - 剩余次数
- 变体：
  - `badge.coupon.default`
  - `badge.ride-card.pending`
  - `badge.ride-card.active`
  - `badge.selected`
- 规格参数：
  - 标签高度：`20`
  - 标签宽度：默认 `48`，可随文案扩展
  - 文案：`12 / Medium / 16 / #FFFFFF`
  - 形状：右上 / 左下异形圆角
  - `pending` 使用黄橙渐变
  - `active` 使用橙红渐变
  - `selected` 使用右上角选中角标，内含完成图标
- 布局规则：
  - 状态标签优先贴所属卡片右上角
  - 优惠标签与状态标签不可在同一角位重叠
- 禁止事项：
  - 不将所有业务状态压缩成同一种 badge
  - 不将状态标签拉伸成按钮尺寸

### 9.4 Navigation Components

#### `top-bar.page-header`

- 使用场景：
  - 地图二级页
  - 支付页
  - 卡券页
- 变体：
  - `default`
  - `payment-context`
  - `coupon-context`
- 禁止事项：
  - 不为单个页面重新定义头部样式

#### `top-bar.profile-header`

- 使用场景：
  - 个人中心
  - 账户相关页
- 变体：
  - `default`
- 禁止事项：
  - 不把功能列表挤入头部

#### `tab.coupon-navigation`

- 使用场景：
  - 卡券状态切换
  - 卡券分类切换
- 变体：
  - 需补充完整定义
- 禁止事项：
  - 不将 tab 当作普通文本标签使用

### 9.5 List Components

#### `list-item.status.default`

- 使用场景：
  - 实名认证
  - 押金资格
  - 账户状态展示
- 变体：
  - `with-status`
- 禁止事项：
  - 不与跳转列表完全同形

#### `list-item.chevron.default`

- 使用场景：
  - 我的行程
  - 关于我们
  - 进入下一层级
- 变体：
  - `divider-on`
  - `divider-off`
- 禁止事项：
  - 不和状态值混塞到一个无规则列表项中

### 9.6 Card Components

#### `card.trip-summary.default`

- 子元素：
  - 卡片外容器
  - 标题区
  - 时间/里程/时长信息区
  - 价格区
  - 可选状态区
- 使用场景：
  - 订单
  - 行程
  - 支付摘要
- 变体：
  - `default`
  - `status-variant`
- 规格参数：
  - 外层宽度：`351`
  - 预览高度：`104`
  - 圆角：`12`
  - 背景：`color.surface.background`
  - 内容左右边距优先：`16`
  - 标题：`16 / Medium / color.text.primary`
  - 辅助信息：`12-14 / Regular / color.text.secondary or muted`
  - 价格主值优先使用 `typography.price.primary`
- 布局规则：
  - 信息区与价格区分栏布局
  - 价格信息视觉优先级高于辅助信息
  - 状态标签不压住标题主信息
- 禁止事项：
  - 不混合状态、时间、价格层级

#### `coupon-card.*`

- 子元素：
  - 卡片外容器
  - 左侧金额区
  - 金额数字
  - 金额单位
  - 中部分割折线
  - 右侧信息区
  - 券标题
  - 有效期
  - 可选不可用原因
  - 可选选中角标
- 使用场景：
  - 优惠券
  - 次卡
  - 抵扣信息
- 变体：
  - `coupon-card.default`
  - `coupon-card.selected`
  - `coupon-card.disabled`
- 规格参数：
  - 外层尺寸：`343 × 88`
  - 圆角：`8`
  - 背景：`color.surface.background`
  - 左侧金额区宽度：约 `107`
  - 右侧信息区宽度：约 `217`
  - 中部分割折线位置：约整体宽度 `31.2%`
  - 金额数字：`36 / Semibold / color.status.error.price`
  - 金额单位：`14 / Medium / color.status.error.price`
  - 标题：`16 / Medium / color.text.primary`
  - 有效期：`13 / Regular / color.text.muted`
  - 不可用原因：`13 / Regular / color.status.error.price`
  - `selected` 角标：右上约 `26 × 20`，异形角标 + 完成图标
- 可选字段：
  - `amount`
  - `unit`
  - `title`
  - `dateRange`
  - `disabledReason`
  - `selected`
- 布局规则：
  - `default` 与 `selected` 使用两行信息：标题 → 有效期
  - `disabled` 使用三行信息：标题 → 有效期 → 不可用原因
  - 金额区固定在左侧，不与信息区混排
  - 标题和有效期始终左对齐，不居中
- 禁止事项：
  - 不省略有效期、金额、状态等核心字段
  - 不将 `selected` 态做成整卡主色填充
  - 不将不可用原因降级为弱灰色说明

#### `card.coupons.default`

- 子元素：
  - 卡片容器
  - 左入口块
  - 右入口块
  - 每个入口内包含标题、数量/说明、箭头
- 使用场景：
  - 个人中心骑行卡 / 优惠券入口
- 变体：
  - `default`
- 规格参数：
  - 外层尺寸：`351 × 52`
  - 圆角：`8`
  - 背景：`color.surface.background`
  - 左右边距：`12`
  - 两侧入口等权分布
- 可选字段：
  - 左入口标题
  - 左入口数量
  - 右入口标题
  - 右入口数量
- 布局规则：
  - 两侧入口保持左右对称
  - 数量信息跟随各自标题，不独占整行
  - 箭头始终贴近入口右缘
- 禁止事项：
  - 不将个人中心所有功能都卡片化

### 9.7 Map Components

#### `map.vehicle-pin.default`

- 子元素：
  - 车辆图标主体
  - 轮组与车身细节
  - 可选点位底座
  - 可选高亮气泡背景
- 使用场景：
  - 地图找车
- 变体：
  - `default`
  - `selected`
- 规格参数：
  - `default` 图标尺寸：`24 × 20`
  - `selected` 整体尺寸：`50 × 70`
  - `selected` 内部车辆主体约：`30 × 25`
  - `selected` 带白色气泡定位底座
- 可选字段：
  - `selected`
  - `recommended` 需在 Figma 中确认是否独立
  - `disabled` 需在 Figma 中确认
- 布局规则：
  - 同屏允许多个 `default`，但同一时刻仅一个 `selected`
  - `selected` 必须带底座，不可仅通过缩放 `default` 替代
- 禁止事项：
  - 不为不同业务任意换 pin 语言

#### `map.current-location`

- 子元素：
  - 外层定位底座
  - 中心实心圆
  - 上方方向箭头
- 使用场景：
  - 当前位置确认
- 变体：
  - `current`
- 规格参数：
  - 整体尺寸：约 `30.4 × 30.4`
  - 主色：`color.functional.blue`
  - 中心圆和底座保持同色系层次
- 布局规则：
  - 当前位置点位于地图层之上、悬浮控件之下
  - 不与车辆 pin 共用同一轮廓
- 禁止事项：
  - 不与目标点视觉混淆

#### `map.target-pin`

- 子元素：
  - 定位点主体
  - 底部尖角落点
  - 可选拖拽态
- 使用场景：
  - 还车点调整
  - 目标位置指示
- 变体：
  - `candidate`
- 规格参数：
  - 样本尺寸：`26 × 38`
  - 颜色与当前位置明显区分
- 布局规则：
  - 始终指向清晰落点
  - 拖拽态保持落点可见，详细拖拽反馈需在 Figma 中确认
- 禁止事项：
  - 不与当前位置同形

#### `map.floating-controls.default`

- 子元素：
  - 定位按钮
  - 刷新按钮
  - 带文案帮助按钮
- 使用场景：
  - 定位
  - 刷新
  - 帮助
- 变体：
  - `default`
- 规格参数：
  - 定位/刷新按钮：`40 × 40`
  - 帮助按钮：`40 × 51`
  - 图标尺寸：`24`
  - 统一圆角：`8`
  - 统一白底 + 轻阴影
  - 垂直堆叠间距：`16`
- 布局规则：
  - 右侧竖向堆叠
  - 与底部面板、底部 CTA 保持避让
- 禁止事项：
  - 不与底部主操作区混层

#### `map.legend.parking-zone`

- 子元素：
  - 外层卡片
  - 24 图标
  - 标签文案
- 使用场景：
  - 地图停车区 / 运营区图例
- 变体：
  - `parking`
  - 其他分区需在 Figma 中确认
- 规格参数：
  - 尺寸：`40 × 49`
  - 圆角：`8`
  - 背景：`color.surface.background`
  - 图标：`24 × 24`
  - 文案：`9 / Semibold / color.brand.primary`
- 布局规则：
  - 图标在上，文案在下
  - 文案居中，不改成按钮式布局
- 禁止事项：
  - 不将图例做成主操作按钮样式

#### `map.warning.restricted`

- 使用场景：
  - 运营区外
  - 禁停区
  - 地图风险说明
- 变体：
  - `warning`
  - `restricted`
- 禁止事项：
  - 不弱化成普通提示

### 9.8 Bottom Sheet Components

#### `bottom-sheet.vehicle-detail.default`

- 使用场景：
  - 用车前确认
  - 车辆详情
- 变体：
  - `unchecked`
  - `checked`
  - `disabled`
- 禁止事项：
  - 不把说明文案塞进主操作区

#### `bottom-sheet.benefit`

- 使用场景：
  - 使用说明
  - 权益说明
- 变体：
  - 当前存在说明型样本
- 禁止事项：
  - 不与确认型底部面板混用信息结构

### 9.9 Dialog Components

#### `dialog.warning.default`

- 使用场景：
  - 运营区外
  - 风险限制
- 变体：
  - `info`
  - `warning`
- 禁止事项：
  - 不只给结论不给处理路径

#### `dialog.confirm.default`

- 使用场景：
  - 确认型弹窗
  - 支付前二次确认
  - 还车前确认
- 变体：
  - `confirm`
  - `warning`
- 禁止事项：
  - 不为每个场景单独发明新壳

### 9.10 Toast & Feedback Components

#### `toast.inline-notice.*`

- 使用场景：
  - 地图风险提醒
  - 位置反馈
  - 运营区外提示
- 变体：
  - `info`
  - `warning`
  - `compact`
- 禁止事项：
  - 不只给抽象提示

#### `feedback.status-notice.*`

- 使用场景：
  - 卡券规则说明
  - 骑行中风险反馈
- 变体：
  - 当前有 `Hint Row / Long Warning` 方向
  - 需补充完整定义
- 禁止事项：
  - 不把长风险说明压成普通 caption

### 9.11 Price & Payment Components

#### `payment.cta.pay-now.default`

- 使用场景：
  - 立即支付
- 变体：
  - `default`
  - `amount-inline`
- 禁止事项：
  - 不把金额拆到按钮外

#### `price.summary.default`

- 使用场景：
  - 支付前费用确认
- 变体：
  - `default`
  - `discount-applied`
- 禁止事项：
  - 不把优惠说明写进总价字段

### 9.12 Empty & Error Components

#### `empty-state.*`

- 使用场景：
  - 暂无内容
  - 暂无订单
  - 暂无网络
  - 搜索无结果
  - 暂无消息
  - 无定位
- 变体：
  - `no-content`
  - `no-order`
  - `no-network`
  - `no-result`
  - `no-message`
  - `no-location`
- 禁止事项：
  - 不用同一个空状态覆盖全部业务场景

#### `error-state.warning.default`

- 使用场景：
  - 异常反馈
  - 区域外
  - 禁停区
- 变体：
  - `warning`
  - `restricted`
- 禁止事项：
  - 不让异常反馈和普通提示同形

### 9.13 Profile Components

#### `profile.header.default`

- 使用场景：
  - 个人中心顶部身份区
- 变体：
  - `default`
  - `unverified`
- 禁止事项：
  - 不把功能列表挤进头部

#### `profile.coupon-entry.default`

- 使用场景：
  - 骑行卡 / 优惠券入口
- 变体：
  - `default`
- 禁止事项：
  - 不与列表组无层级混排

#### `profile.list.default`

- 子元素：
  - 列表项容器
  - 左侧标题
  - 右侧状态值或箭头
  - 可选分割线/卡片边界
- 使用场景：
  - 个人中心功能导航
- 变体：
  - `status`
  - `chevron`
- 规格参数：
  - 单行尺寸：`351 × 48`
  - 背景：`color.surface.background`
  - 圆角：`8`
  - 内边距：左右 `12`，上下 `13`
  - 左侧标题：`14 / Regular / #313131`
  - 右侧状态：`12 / Regular / #999999`
  - 箭头尺寸：`13 × 13`
  - 右侧状态区间距：`4`
- 可选字段：
  - `label`
  - `statusText`
  - `showChevron`
  - `clickable`
- 布局规则：
  - 左右两端对齐
  - 标题不换行，状态值右对齐
  - `status` 变体允许“状态值 + 箭头”
  - `chevron` 变体仅保留箭头
- 禁止事项：
  - 不把全部信息卡片化
  - 不把状态文字做成与标题同级的大字号

---

## 11. Business Patterns

本章只定义由多个组件组合形成的稳定业务模式，不以完整页面截图作为规范主体。

### 10.1 Map + Floating Controls + Bottom Sheet

- 组成：
  - 地图层
  - 车辆点位
  - 悬浮控件
  - 风险提示层
  - 底部业务面板
- 使用场景：
  - 地图首页
  - 选车页
- 生成要求：
  - 地图先于信息层
  - 底部面板晚于地图信息出现

```md
if page_goal includes 地图浏览 or 选车:
  use pattern.map_browse.default
  required_components:
    - top-bar.page-header
    - map.vehicle-pin.default
    - map.current-location
    - map.floating-controls.default
    - map.legend.parking-zone
    - bottom-sheet.vehicle-detail.default or bottomActionBar.scan.default
  optional_components:
    - map.warning.restricted
    - toast.inline-notice.compact
  output_structure:
    - top_bar
    - map_layer
    - pin_layer
    - floating_controls
    - legend_or_warning
    - bottom_sheet_or_bottom_action_bar
  forbidden:
    - profile components
    - coupon-card.*
    - promotionRed button unless selling benefits
```

### 10.2 Vehicle Selected Pattern

- 组成：
  - 选中车辆 Pin
  - 车辆详情 Bottom Sheet
  - 距离 / 电量 / 价格信息
  - 用车主 CTA
- 使用场景：
  - 选车确认
- 生成要求：
  - 选中态必须通过 pin 与底部信息同时强化

```md
if page_goal includes 车辆选择确认 or 已选中车辆:
  use pattern.vehicle_selected.default
  required_components:
    - top-bar.page-header
    - map.vehicle-pin.selected
    - map.floating-controls.default
    - bottom-sheet.vehicle-detail.default
    - button.primary.default or bottomActionBar.primary.default
  optional_components:
    - tag.filter-pill
    - feedback.status-notice.*
  output_structure:
    - top_bar
    - map_layer
    - selected_vehicle_pin
    - floating_controls
    - vehicle_detail_sheet
    - primary_action
  forbidden:
    - multiple selected pins at same time
    - recommendation bar as main action
```

### 10.3 Payment Selection Pattern

- 组成：
  - 行程摘要卡
  - 卡券选择区
  - 费用摘要
  - 支付 CTA
- 使用场景：
  - 支付确认
- 生成要求：
  - 价格信息层级高于说明
  - 卡券抵扣必须独立表达

```md
if page_goal includes 支付 or 待支付 or 费用确认:
  use pattern.payment_selection.default
  required_components:
    - top-bar.page-header
    - card.trip-summary.default
    - coupon-card.*
    - price.summary.default
    - payment.cta.pay-now.default
  optional_components:
    - button.payment.apply
    - feedback.status-notice.*
    - bottomActionBar.dual.dialog
  output_structure:
    - top_bar
    - trip_summary
    - coupon_selection_section
    - fee_summary
    - payment_cta
  forbidden:
    - promotionRed unless buying card_or_coupon_or_package
    - pill buttons as pay action
    - price info below low-priority explanatory copy
```

### 10.4 Restricted Zone Warning Pattern

- 组成：
  - 风险提示
  - 地图风险区说明
  - 限制型弹窗
  - 次级 / 主操作按钮
- 使用场景：
  - 运营区外
  - 禁停区
- 生成要求：
  - 风险原因、处理路径、按钮动作三者必须同时存在

```md
if page_goal includes 禁停区反馈 or 运营区外警告 or 限制还车:
  use pattern.restricted_warning.default
  required_components:
    - map.warning.restricted
    - dialog.warning.default or dialog.confirm.default
    - button.secondary.default
    - button.primary.default or bottomActionBar.dual.dialog
  optional_components:
    - map.legend.parking-zone
    - toast.inline-notice.warning
  output_structure:
    - map_or_context_layer
    - warning_notice
    - restricted_dialog
    - primary_secondary_actions
  forbidden:
    - hide reason text
    - single weak text replacing actionable warning
```

### 10.5 Profile Menu Pattern

- 组成：
  - 个人头部
  - 卡券入口
  - 列表组
- 使用场景：
  - 个人中心
- 生成要求：
  - 身份信息区与功能导航区必须分层

```md
if page_goal includes 个人中心 or 账户入口:
  use pattern.profile_menu.default
  required_components:
    - top-bar.profile-header
    - profile.header.default
    - profile.coupon-entry.default
    - profile.list.default
  optional_components:
    - survey.banner
    - profile.header.unverified
  output_structure:
    - profile_header
    - coupon_entry
    - function_list_group
    - optional_logout
  forbidden:
    - map pins
    - payment cta as persistent bottom action
```

### 10.6 Empty State Pattern

- 组成：
  - 空状态插图
  - 标题
  - 说明
  - 可选动作
- 使用场景：
  - 无内容
  - 无订单
  - 无网络
- 生成要求：
  - 根据语义选择对应 empty-state 变体

```md
if page_goal includes 空状态 or 无结果 or 无网络 or 无定位:
  use pattern.empty_state.default
  required_components:
    - empty-state.*
  optional_components:
    - top-bar.page-header
    - button.primary.default
    - toast.inline-notice.info
  output_structure:
    - top_bar_optional
    - empty_state
    - optional_action
  forbidden:
    - use generic no-content illustration for every case
    - attach unrelated business cards below empty state
```

---

## 12. Page Templates

页面模板只定义结构骨架，不代替最终 UI。

### 11.1 首页地图模板

- 固定区：
  - 顶部导航
  - 悬浮控件
  - 底部操作区
- 滚动区：
  - 无主滚动，地图为主画布
- 核心组件：
  - `map.vehicle-pin.*`
  - `map.floating-controls.*`
  - `bottomActionBar.scan.default`

```md
if page_type == home_map:
  use template.home_map
  input_conditions:
    - primary_goal = 找车 or 扫码用车
    - map_is_primary_canvas = true
  required_components:
    - top-bar.page-header
    - map.vehicle-pin.default
    - map.current-location
    - map.floating-controls.default
    - bottomActionBar.scan.default
  optional_components:
    - map.legend.parking-zone
    - map.warning.restricted
  output_structure:
    - fixed.top_bar
    - full.map_canvas
    - overlay.pin_layer
    - overlay.floating_controls
    - overlay.legend_or_warning
    - fixed.bottom_action_bar
```

### 11.2 车辆选择模板

- 固定区：
  - 顶部导航
  - 地图层
  - 车辆详情面板
- 核心组件：
  - `map.vehicle-pin.selected`
  - `bottom-sheet.vehicle-detail.*`

```md
if page_type == vehicle_selection:
  use template.vehicle_selection
  input_conditions:
    - selected_vehicle_exists = true
  required_components:
    - top-bar.page-header
    - map.vehicle-pin.selected
    - map.floating-controls.default
    - bottom-sheet.vehicle-detail.default
  optional_components:
    - button.primary.default
    - feedback.status-notice.*
  output_structure:
    - fixed.top_bar
    - map_canvas
    - selected_pin_layer
    - floating_controls
    - fixed_or_docked.vehicle_detail_sheet
```

### 11.3 支付模板

- 固定区：
  - 顶部导航
  - 底部支付 CTA
- 滚动区：
  - 行程摘要
  - 卡券区
  - 费用摘要
- 核心组件：
  - `card.trip-summary`
  - `price.summary.*`
  - `payment.cta.pay-now.default`

```md
if page_type == payment:
  use template.payment
  input_conditions:
    - page_goal includes 支付 or 待支付
  required_components:
    - top-bar.page-header
    - card.trip-summary.default
    - coupon-card.*
    - price.summary.default
    - payment.cta.pay-now.default
  optional_components:
    - button.payment.apply
    - feedback.status-notice.*
  output_structure:
    - fixed.top_bar
    - scroll.trip_summary
    - scroll.coupon_section
    - scroll.fee_summary
    - fixed.bottom_payment_cta
  forbidden:
    - promotionRed unless buying card_or_coupon_or_package
```

### 11.4 个人中心模板

- 固定区：
  - 个人头部
- 滚动区：
  - 卡券入口
  - 功能列表
- 核心组件：
  - `profile.header.*`
  - `profile.coupon-entry.default`
  - `profile.list.default`

```md
if page_type == profile:
  use template.profile
  input_conditions:
    - page_goal includes 个人中心 or 账户管理
  required_components:
    - top-bar.profile-header
    - profile.header.default
    - profile.coupon-entry.default
    - profile.list.default
  optional_components:
    - survey.banner
    - profile.header.unverified
  output_structure:
    - fixed.profile_header
    - scroll.coupon_entry
    - scroll.function_list
    - optional.logout_action
```

### 11.5 空状态模板

- 固定区：
  - 顶部导航，可选
- 主体区：
  - `empty-state.*`
- 核心规则：
  - 插图与文案必须一一对应具体业务语义

```md
if page_type == empty_state:
  use template.empty_state
  input_conditions:
    - no_content or no_order or no_network or no_result or no_location
  required_components:
    - empty-state.*
  optional_components:
    - top-bar.page-header
    - button.primary.default
  output_structure:
    - top_bar_optional
    - centered.empty_state
    - optional.bottom_action
```

### 11.6 异常弹窗模板

- 固定区：
  - Mask
  - Dialog
- 核心组件：
  - `dialog.warning.default`
  - `dialog.confirm.default`
  - `button.secondary.default`
  - `button.primary.default`
- 核心规则：
  - 原因、处理路径、主次动作必须同屏呈现

```md
if page_type == exception_dialog:
  use template.exception_dialog
  input_conditions:
    - risk or exception or permission_block or restricted_operation
  required_components:
    - color.overlay.mask
    - dialog.warning.default or dialog.confirm.default
    - button.secondary.default
    - button.primary.default or bottomActionBar.dual.dialog
  optional_components:
    - toast.inline-notice.warning
  output_structure:
    - mask
    - centered.dialog_shell
    - dialog_title
    - dialog_body
    - primary_secondary_actions
```
- 核心组件：
  - `dialog.warning.*`
  - `dialog.confirm.*`
- 核心规则：
  - 风险说明优先于操作按钮

---

## 13. Naming Convention

### 12.1 Token Naming

- 颜色：
  - `color.brand.primary`
  - `color.text.primary`
  - `color.surface.background`
- 字体：
  - `typography.heading.h1`
  - `typography.body.primary`
  - `typography.price.primary`
- 间距：
  - `spacing.16`
- 圆角：
  - `radius.lg`
- 阴影：
  - `shadow.card`
  - 注：当前 Figma 章节写法为 `elevation.*`，导出时可按实现决定是否映射为 `shadow.*`

### 12.2 Component Naming

- 命名结构：
  - `component.category.variant.state`
- 示例：
  - `button.primary.default`
  - `coupon-card.selected`
  - `bottom-sheet.payment`
  - `dialog.warning.restricted-zone`

### 12.3 Bottom Action Bar Naming

- `bottomActionBar.primary.default`
- `bottomActionBar.scan.default`
- `bottomActionBar.scan.disabled`
- `bottomActionBar.promotionRed.default`
- `bottomActionBar.recommendation.default`
- `bottomActionBar.disabled.default`
- `bottomActionBar.dual.default`
- `bottomActionBar.dual.dialog`
- `bottomActionBar.triple.default`
- `bottomActionBar.hintText.default`
- `bottomActionBar.safeArea.ios`

### 12.4 Naming Rules

- 同类组件必须沿用同一命名轴，不得出现同义不同名。
- 业务文案变化不构成新组件命名理由。
- 如果是结构变化，优先定义为 variant；如果是语义变化，再考虑新的 category。

---

## 14. Codex 页面生成规则

本章是 Codex 生成新页面时必须执行的硬约束。

### 13.1 总规则

- 只能使用本文档已确认的 token 与组件。
- 不得引入通用 UI Kit 样式替代当前项目风格。
- 若遇到规范缺失项，必须标注“需确认”，不得自行编造新样式。
- 页面生成必须优先复用已有组件与业务模式。

### 13.2 Bottom Action Bar 选择规则

- 如果主操作是“扫码用车”：
  - 使用 `bottomActionBar.scan.default`
- 如果主操作是普通确认 / 继续 / 提交：
  - 使用 `bottomActionBar.primary.default`
- 如果主操作是购买骑行卡 / 购买优惠券 / 购买套餐 / 活动权益购买：
  - 使用 `bottomActionBar.promotionRed.default`
- 如果是推荐附近车辆 / 推荐入口：
  - 使用 `bottomActionBar.recommendation.default`
- 如果操作条件不满足：
  - 使用 `bottomActionBar.disabled.default`
- 如果同时存在主操作和次操作：
  - 使用 `bottomActionBar.dual.default`
- 如果位于底部弹窗中，且同时存在主次操作：
  - 使用 `bottomActionBar.dual.dialog`
- 如果底部需要 `3` 个功能按钮：
  - 使用 `bottomActionBar.triple.default`

### 13.3 Bottom Action Bar 强约束

- 底部 bar 最多展示 `3` 个按钮。
- 超过 `3` 个按钮时，必须重组信息架构，不允许继续横向加按钮。
- 红色按钮只允许用于：
  - 购买骑行卡
  - 购买优惠券
  - 购买套餐
  - 活动权益购买
  - 限时优惠转化
- 红色按钮禁止用于：
  - 扫码用车
  - 普通确认
  - 还车确认
  - 异常确认
  - 常规支付确认
  - 权限确认
  - 查看详情

### 13.4 Hint Text 规则

- Hint Text 不是固定必选项。
- 只有存在以下场景时才显示：
  - 服务区外禁止用车
  - 当前区域不可用
  - 定位失败
  - 权限未开启
  - 网络异常
  - 当前无可用车辆
  - 购买后生效说明
  - 操作限制说明
  - 风险提示
- 以下场景默认不显示：
  - 扫码用车
  - 普通确认
  - 查看详情
  - 返回首页
  - 无额外限制说明
- Hint Text 不得重复按钮文案。

### 13.5 页面生成自检清单

- 是否优先复用了现有 token，而不是新建颜色、字号、圆角、阴影？
- 是否优先复用了现有组件，而不是重新画相似结构？
- 页面是否只有一个最高优先级主操作？
- 地图页面是否满足“地图层 > 悬浮控件 > 提示层 > 底部操作层”的结构？
- 支付页面是否保证价格层级高于辅助说明？
- 风险 / 异常页面是否同时包含原因、处理路径、操作按钮？
- Empty State 是否使用了正确语义的变体？
- Bottom Action Bar 是否选择了正确变体？
- 红色按钮是否只用于营销转化场景？
- 扫码用车是否使用了 `Scan Bar` 而非普通主按钮？
- 禁用态是否使用了灰色不可点击按钮？
- Recommendation 场景是否使用了浅蓝推荐按钮？
- Hint Text 是否根据业务场景判断，而不是强行固定出现？
- 底部按钮数量是否 `<= 3`？
- 弹窗中的主次操作是否使用了 `bottomActionBar.dual.dialog`？
- 三功能底部场景是否使用了 `bottomActionBar.triple.default`？
- Safe Area 是否保留？

---

## 15. Audit Issues

以下问题来自当前规范盘点阶段，后续页面生成时必须作为风险项处理。

### 已识别问题

- Typography 章节未完整明确全局字体 family，需在 Figma 中确认。
- Elevation 章节存在层级名称，但缺少明确参数值，需在 Figma 中确认。
- Icon System 有分类与尺寸规则，但缺少完整图标清单与命名映射。
- Tag & Badge 章节已有真实展示，但缺少完整变体规则。
- Navigation 中 Tab 规则未完全写实，需补充 active/default 等精确定义。
- Coupon Card 已有视觉展示，但变体命名尚未完全结构化。
- Dialog 章节中 `Candidate` 语义仍需收口。
- Toast / Feedback 中部分变体说明不完整，需补充。
- Business Patterns 章节当前来自盘点逻辑整理，原 Figma 节点中未完整落版。
- Page Templates 章节当前来自盘点逻辑整理，原 Figma 节点中未完整落版。
- Audit Issues 本章本身尚未在 Figma 规范板完整落版。

### 生成策略

- 对于已确认项：严格按本文档执行。
- 对于“需在 Figma 中确认”的项：生成时保守复用最接近现有样式，不新增新规范。
- 对于缺少变体的组件：优先复用最接近变体，并在结果说明中标记“需补充变体”。

---

## 16. 使用说明

### 15.1 设计师使用方式

- 新页面设计前先从本文档中选择对应业务模式与页面模板。
- 优先从组件系统中选取现有组件，不直接从旧页面截图拷贝样式。
- 若发现新需求无法落入当前组件体系，应先记录为“需确认”。

### 15.2 前端使用方式

- 将本文档中的 token 名称、组件命名和状态约束作为实现依据。
- 对齐颜色、字号、间距、圆角、状态反馈逻辑。
- 避免在代码层新增与文档不一致的视觉常量。

### 15.3 Codex 使用方式

- Codex 在生成新页面时必须先读本文档。
- 生成顺序建议为：
  1. 确认业务属于哪一类页面模板
  2. 选择对应业务模式
  3. 选取组件与变体
  4. 应用 token
  5. 按自检清单校验
- 对于缺失项，Codex 必须显式标注“需确认”，不得直接编造。

### 15.4 更新原则

- 新增颜色、字号、圆角、阴影前，必须先评估是否可被现有 token 吸收。
- 新增组件前，必须先评估是否可由现有组件新增 variant 解决。
- 若底部主操作发生变化，必须先检查是否已落入 Bottom Action Bar 规则。
- 任何营销转化按钮都必须复核红色按钮使用限制。

### 15.5 文档维护建议

- 每次 Figma 规范板更新后，优先同步本文档。
- 每次新增业务页面时，先判断属于现有模板还是需要补充新模板。
- 保持本文档作为“唯一生成输入”，避免多个分散文档同时约束同一页面生成。

---
