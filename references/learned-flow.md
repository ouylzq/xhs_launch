# 小红书创作平台图文发布流程学习笔记

> 状态：已学习登录态发布页入口的视觉锚点；DOM/Accessibility 选择器和图文上传页内部控件仍待后续截图或页面结构补充。OpenClaw/Qclaw 自动化细节见 `ui-automation-spec.md`。

## 固定入口

优先打开指定图文入口：

```text
https://creator.xiaohongshu.com/publish/publish?source=official&from=menu&target=image
```

如果用户提供的是官方发布入口，也可打开：

```text
https://creator.xiaohongshu.com/publish/publish?source=official
```

## 已学习界面：登录态官方发布页

来源截图：`截屏2026-07-01 13.23.43.png`、`截屏2026-07-01 13.40.00.png`

### 页面整体布局

- 左上角显示“小红书 / 创作服务平台”，说明已进入创作服务平台。
- 左侧红色主按钮为“发布笔记”，右侧有下拉箭头。
- 左侧导航包含：首页、笔记管理、数据看板、活动中心、笔记灵感、创作学院、创作百科。
- 顶部发布类型标签从左到右为：上传视频、上传图文、写长文、发播客。
- 截图中默认选中“上传视频”，页面中间是视频上传区域，按钮文案为“上传视频”。
- 右上角显示账号昵称和“草稿箱(0)”，说明当前处于登录态。

### 从官方发布页切换到上传图文

当打开 `https://creator.xiaohongshu.com/publish/publish?source=official` 后，如果看到顶部标签栏且当前停在“上传视频”：

1. 确认页面右上角有账号信息，表示已登录。
2. 在页面上方标签栏点击“上传图文”。
3. 等待中间上传区域从“上传视频”切换为图文上传区域。
4. 如果页面仍显示“上传视频”按钮或视频格式说明，说明切换未完成，需要再次等待或重新点击“上传图文”。
5. 切换成功后再继续学习图片上传、标题、正文、话题、定时发布等控件。

当前已观测到“上传图文”的 HTML、CSS selector 和绝对 XPath：

```html
<span data-v-64eefb81="" class="title">上传图文</span>
```

```css
#web > div > div > div > div.header > div.header-tabs > div:nth-child(5) > span
```

```xpath
//*[@id="web"]/div/div/div/div[1]/div[1]/div[5]/span
```

`data-v-64eefb81` 和绝对 XPath 只能作为临时线索或 fallback。更稳的自动化策略见 `ui-automation-spec.md` 和 `locator-architecture.md`：优先在 `header-tabs` 容器内按 `span.title` + 可见文本“上传图文”定位，或使用 tab/role/name。

### Agent 操作建议

- 优先尝试直接访问带 `target=image` 的固定入口。
- 如果被重定向到不带 `target=image` 的官方发布页，则点击顶部“上传图文”标签切换。
- 自动化时优先用 DOM/Accessibility 定位“上传图文”标签；当前截图只能确认视觉文字位置，尚未确认稳定 selector。
- DOM 不可用时可用视觉文字定位作为兜底，但不要写死绝对坐标。
- 不要点击中间“上传视频”按钮；该按钮属于视频发布流程。
- 如果顶部没有“上传图文”标签，先记录页面状态并向用户索要截图、DOM 或 accessibility tree。

### 自动化缺口

当前截图只能支持以下结论：

- 页面已登录。
- 当前处于官方发布页/视频默认页。
- 顶部存在“上传图文”视觉入口。

当前还不能支持以下结论：

- “上传图文”的稳定 CSS selector。
- 该标签是否有 `role=tab`、`aria-selected` 或其他可访问性名称。
- 点击后图文页的上传控件、文件 input、标题框、正文框 DOM。

## 已学习界面：图文上传页

来源截图：`截屏2026-07-01 13.45.09.png`

### 页面整体布局

- 顶部发布类型标签仍为：上传视频、上传图文、写长文、发播客。
- “上传图文”标签高亮，说明已从视频默认页切换成功。
- 主区域中央显示图片图标，提示文案为“上传图片，或将文字生成图片”。
- 主区域中央有两个按钮：红色“上传图片”和浅色“文字配图”。
- 当前目标流程是“文字配图”，不是直接上传本地图片；“上传图片”只作为备用路径记录。
- 底部说明区包含：图片大小、图片格式、图片分辨率。
- 右侧仍有“遇到问题”浮动入口，右上角仍显示账号和草稿箱。

### 图文上传页状态判断

可用以下视觉锚点判断进入 `image_upload_page`：

- 顶部“上传图文”高亮。
- 主区域出现“上传图片，或将文字生成图片”。
- 主区域出现红色“上传图片”按钮。
- 底部出现图片相关说明，而不是视频大小/格式/分辨率说明。

### 已观测 DOM

当前用户再次提供的“上传图文”标签 HTML 与 XPath 和视频默认页一致：

```html
<span data-v-64eefb81="" class="title">上传图文</span>
```

```xpath
//*[@id="web"]/div/div/div/div[1]/div[1]/div[5]/span
```

说明：该元素可用于判断图文 tab 位置，但图文上传页的关键下一步应定位主区域“上传图片”按钮或实际 `input[type=file]`，仍需用户继续提供上传按钮 HTML/selector 或上传区域 DOM。

## 已学习界面：文字配图编辑页

来源截图：`截屏2026-07-01 14.05.00.png`、`截屏2026-07-01 14.12.50.png`

### 页面整体布局

- 左上主内容区标题显示“写文字”，左侧有返回箭头。
- 页面中央是一个竖版卡片编辑器，提示文案为“真诚分享经验或资讯，提个问题也不错”。
- 卡片左下角有“表情”入口。
- 卡片右侧有“再写一张”入口。
- 卡片下方有“生成图片”按钮，截图中按钮颜色较浅，可能需要输入文字后才可点击。

### 文本输入区

用户提供的输入区 selector：

```css
#web > div > div > div.card-editor-container > div > div.edit-text-item-container > div > div.swiper-wrapper > div.swiper-slide.text-editor-slide.focused.swiper-slide-active > div > div.editor-content.content-mode > div > div > p
```

输入后观测到的 selector 变体：

```css
#web > div > div > div.card-editor-container > div > div.edit-text-item-container > div > div.swiper-wrapper > div.swiper-slide.swiper-slide-active.text-editor-slide.focused > div > div.editor-content.content-mode > div > div > p
```

说明：两个 selector 只是在 `swiper-slide` 的 class 顺序不同，本质都指向当前激活 slide 内的 `p`。该元素是“文字配图文案输入区”，不是最终小红书笔记标题字段。自动化中应命名为 `text_to_image_editor_input`，用于输入生成图片的文字内容。真正的笔记标题/正文需要等生成图片后继续学习。

推荐定位策略：

- 优先在 `card-editor-container` 内查找当前激活的 `.swiper-slide-active`。
- 在该 slide 内查找 `.editor-content.content-mode p`。
- 点击/聚焦该 `p` 后输入 `text_to_image_prompt` 或从正文中抽取的配图文案。
- 输入后校验 `p.textContent` 包含目标文字。
- 截图中输入“这是测试标题”后，左下角出现“自动保存于 14:12”，可作为保存状态参考。

### 生成图片按钮

用户提供的生成按钮 selector：

```css
#web > div > div > div.card-editor-container > div > div.edit-text-button-container > div > span
```

说明：该 selector 指向“生成图片”按钮内层 `span`。推荐自动化时优先按可见文本“生成图片”定位，或在 `.edit-text-button-container` 内查找文本为“生成图片”的可点击父元素；使用该 selector 时应向上找到最近可点击容器后点击。

## 已学习界面：文字配图预览页

来源截图：`截屏2026-07-01 14.20.02.png`

### 页面整体布局

- 左上主内容区标题显示“预览图片”，左侧有返回箭头。
- 页面左侧大区域展示已生成的文字配图预览图。
- 右侧为模板/样式选择区，顶部文案为“选择一个喜欢的卡片”。
- 右侧有多个模板卡片，如“基础”“边框”“涂鸦”“梦境”“光影”“手写”等。
- 底部左侧有红色“下一步”按钮，旁边显示自动保存时间。

### 下一步按钮

用户提供 selector：

```css
#web > div > div > div.image-editor-container > div.overview-footer > button > div > span
```

说明：该 selector 指向“下一步”按钮内部 `span`。推荐优先在 `.image-editor-container .overview-footer` 内按可见文本“下一步”定位，并点击最近的 `button`。

## 已学习界面：最终发布编辑页

来源截图：`截屏2026-07-01 19.12.45.png`

### 页面整体布局

- 左上方显示“返回”。
- 左侧主编辑区上半部分为“图片编辑”，显示生成后的图片缩略图。
- 左侧主编辑区中部为标题和正文编辑区域，提示“填写标题会有更多赞哦”。
- 右侧是手机预览区，展示最终笔记在小红书内的预览效果。
- 底部有“暂存离开”和红色“发布”按钮。
- 顶部有“笔记预览 / 封面预览”切换。

### 最终标题输入框

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-base > div > div.flex > div.input > div.d-input-wrapper.d-inline-block.c-input_inner > div > input
```

说明：该 selector 指向最终小红书笔记标题输入框。推荐优先在 `.publish-page-container` 内查找标题输入区域，结合 placeholder/周围文案“填写标题会有更多赞哦”定位；该长 selector 作为 fallback。

### 最终正文输入框

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-base > div > div.editor-container > div.editor-content > div > div
```

说明：该 selector 指向最终小红书笔记正文编辑器。推荐优先在 `.publish-page-container .editor-container .editor-content` 内定位可编辑区域；该长 selector 作为 fallback。

### 发布按钮

用户提供 selector：

```css
div > div > button.ce-btn.bg-red
```

说明：该 selector 可匹配底部红色发布按钮，也可能在定时发布开启后匹配真正的定时发布按钮。必须结合当前发布模式和按钮文本/上下文校验，且点击前必须请求用户确认。

### 定时发布开关

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-settings > div.publish-page-content-settings-content > div.post-time-wrapper > div > div > div > div.custom-switch-switch > div > div > div > span
```

说明：该 selector 指向定时发布开关内部 `span`。推荐优先在 `.publish-page-content-settings` 内按“定时发布/发布时间/post-time”相关区域定位开关；使用该 selector 时应向上找到可点击 switch 容器再点击。打开后仍需继续学习日期/时间选择器。

定时发布开启后，真正的定时发布按钮仍使用红色按钮 selector：

```css
div > div > button.ce-btn.bg-red
```

必须在选择并确认定时时间后，且用户最终确认后才能点击。

## 已学习界面：定时发布时间选择器

来源截图：`截屏2026-07-01 19.28.55.png`

### 页面整体布局

- 位于最终发布编辑页左侧“更多设置”区域。
- “定时发布”开关打开后，页面出现日期时间选择器浮层。
- 选择器左侧是日历，显示月份标题，例如“2026年 7月”，左右有月份切换箭头。
- 选择器右侧是时间列，包含小时和分钟两列；截图中选中 `20时`、`25分`。
- 下方输入/显示框显示完整时间，例如 `2026-07-01 20:25`。
- 底部红色按钮文案变为“定时发布”。

### 日期时间选择器

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-settings > div.publish-page-content-settings-content > div.post-time-wrapper > div.date-picker-container > div > div > div > div.d-datepicker-content
```

说明：该 selector 指向日期时间选择器内容区。推荐在 `post-time-wrapper .date-picker-container` 内定位日期、小时、分钟选项。选择时间后必须校验页面显示值等于用户确认的发布时间。

日期单元格示例 selector：

```css
body > div.d-popover.d-popover-default.post-time-date-picker-popover-class > div > div.d-datepicker-calendar > div.d-datepicker-dates-wrapper > div > div:nth-child(3) > div:nth-child(3) > div.d-datepicker-cell-center > div > span
```

小时单元格示例 selector：

```css
body > div.d-popover.d-popover-default.post-time-date-picker-popover-class > div > div.d-timepicker-body > div:nth-child(1) > div:nth-child(22) > span
```

分钟单元格示例 selector：

```css
body > div.d-popover.d-popover-default.post-time-date-picker-popover-class > div > div.d-timepicker-body > div:nth-child(3) > div:nth-child(27) > span
```

说明：这些 `nth-child` selector 是具体日期/小时/分钟的示例，不应写死。自动化应在 `post-time-date-picker-popover-class` 浮层内按目标日期数字、目标小时、目标分钟文本选择对应单元格。

## 已学习界面：话题候选列表

来源截图：`截屏2026-07-01 19.29.20.png`

### 页面整体布局

- 在最终正文编辑区输入 `#` 或话题关键词后，正文区下方弹出话题候选列表。
- 候选列表每行左侧是话题名，例如 `#测试话题99`、`#测试话题005`。
- 每行右侧显示浏览量，例如 `4.3亿浏览`、`2.7亿浏览`。
- 正文区域右侧已出现被选中的话题 chip，例如 `#测试话题0921`。

### 话题输入策略

- 可先在正文编辑器输入 `#` + 话题关键词。
- 如果弹出候选列表，优先选择与目标话题完全匹配或最接近的候选项。
- 如果已形成话题 chip，需要校验正文区域或 chip 区包含目标话题文本。
- 如果候选列表阻塞继续输入，先选择候选或点击正文空白处确认。

话题候选可点击点示例 selector：

```css
#creator-editor-topic-container > div.item.is-selected > span.name
```

说明：该 selector 指向当前选中的候选话题名。自动化应在 `#creator-editor-topic-container` 内按目标话题文本选择候选项；`.is-selected` 可能随键盘/鼠标选择变化，不应作为唯一定位条件。

## 页面状态识别

| 状态 | 识别特征 | 处理方式 |
|---|---|---|
| 登录态官方发布页 | 左上角“创作服务平台”；顶部有“上传视频 / 上传图文 / 写长文 / 发播客”；右上角有账号信息 | 点击顶部“上传图文”切换到图文上传 |
| 视频上传页 | 顶部“上传视频”高亮；中间按钮为“上传视频”；下方有视频大小、格式、分辨率说明 | 不上传，点击顶部“上传图文” |
| 图文上传页 | 顶部“上传图文”高亮；主区域有“上传图片，或将文字生成图片”；按钮有“上传图片”和“文字配图” | 优先定位“文字配图”，进入文字生成图片流程；“上传图片”仅作备用路径 |
| 文字配图编辑页 | 标题“写文字”；中央卡片提示“真诚分享经验或资讯，提个问题也不错”；下方有“生成图片”按钮 | 在卡片编辑器输入文字配图文案，等待生成按钮可用 |
| 文字配图预览页 | 标题“预览图片”；左侧显示生成图预览；右侧显示卡片模板；底部有“下一步” | 可选模板后点击“下一步”进入最终发布编辑页 |
| 最终发布编辑页 | 左侧有图片编辑、标题/正文编辑区；右侧手机预览；底部有“暂存离开”和“发布” | 填写最终标题、正文、话题，之后学习发布和定时发布设置 |
| 定时发布时间选择器 | 定时发布开关开启；出现日历、小时列、分钟列；下方显示完整发布时间 | 选择日期、小时、分钟，校验显示时间后再定时发布 |
| 话题候选列表 | 正文区输入话题后出现候选列表；候选行包含话题名和浏览量 | 选择匹配话题并校验 chip/正文包含目标话题 |
| 登录页 | 待补充 | 请用户手动登录 |
| 人机校验/风控 | 待补充 | 暂停，请用户手动完成 |
| 创作者首页/中间页 | 待补充 | 记录跳转路径，再进入图文发布 |
| 发布成功页 | 待补充 | 记录成功提示或笔记链接 |

## 待学习控件

### 文字配图（主路径）

- 入口位置：图文上传页主区域，位于红色“上传图片”按钮右侧的浅色按钮。
- 已提供 CSS selector：`#web > div > div > div > div.upload-content > div.upload-wrapper > div > div > div > button.d-button.d-button-default.d-button-with-content.--color-static.bold.--color-bg-fill.--color-text-paragraph.custom-button.white.upload-button.text2image-button > div > span > span > span`
- 推荐定位策略：主上传区域内按可见文本“文字配图”定位，或查找包含 `text2image-button` class 的 button。
- 点击后状态：待补充，需要下一张截图。
- 成功判定：待补充，预计进入文字生成图片编辑/配置流程。

### 上传图片（备用路径）

- 当前不是主流程，仅作为备用发布路径记录。
- 入口位置：图文上传页主区域，红色“上传图片”按钮。
- 选择器/可访问名称：待补充。
- 支持批量上传：待补充。
- 上传完成判定：待补充。
- 失败提示：待补充。

### 文字配图文案输入区

- 控件位置：文字配图编辑页中央竖版卡片内。
- 已提供 selector：`#web > div > div > div.card-editor-container > div > div.edit-text-item-container > div > div.swiper-wrapper > div.swiper-slide.text-editor-slide.focused.swiper-slide-active > div > div.editor-content.content-mode > div > div > p`
- 推荐定位策略：`card-editor-container` 内 `.swiper-slide-active .editor-content.content-mode p`。
- 输入内容：优先使用 `text_to_image_prompt`，或由下游助手提供专门的 `text_to_image_cards[].text`。
- 输入完成判定：`p.textContent` 包含目标文字。

### 标题

- 控件位置：最终发布编辑页左侧标题输入区。
- 已提供 selector：`#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-base > div > div.flex > div.input > div.d-input-wrapper.d-inline-block.c-input_inner > div > input`
- 推荐定位策略：`.publish-page-container` 内查找标题输入区域，结合 placeholder/周围文案“填写标题会有更多赞哦”。
- 输入内容：下游 payload 的 `title`。
- 输入完成判定：input value 等于目标标题。

### 正文

- 控件位置：最终发布编辑页左侧正文编辑区。
- 已提供 selector：`#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-base > div > div.editor-container > div.editor-content > div > div`
- 推荐定位策略：`.publish-page-container .editor-container .editor-content` 内查找可编辑区域。
- 输入内容：下游 payload 的 `body` 和 `topics`。
- 支持换行：待验证。
- 话题插入方式：输入 `#` + 话题关键词会弹出候选列表；选择匹配候选后形成话题 chip。
- 输入完成判定：正文编辑器 textContent 包含目标正文片段；话题 chip 或正文包含目标话题。

### 封面

- 是否可选：待补充
- 设置入口：待补充
- 默认策略：待补充
- 裁剪/确认流程：待补充

### 定时发布

- 设置入口：最终发布编辑页“更多设置”区域的“定时发布”开关。
- 开关 selector：`#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-settings > div.publish-page-content-settings-content > div.post-time-wrapper > div > div > div > div.custom-switch-switch > div > div > div > span`
- 日期时间选择器 selector：`#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-settings > div.publish-page-content-settings-content > div.post-time-wrapper > div.date-picker-container > div > div > div > div.d-datepicker-content`
- 日期选择方式：日历面板选择具体日期，左右箭头切换月份。
- 时间选择方式：右侧小时列和分钟列分别选择。
- 选定时间显示：下方显示完整时间，例如 `2026-07-01 20:25`。
- 可选时间范围：待验证。
- 确认按钮：底部红色 `div > div > button.ce-btn.bg-red`，定时开关开启且时间匹配后语义为定时发布。

### 发布按钮

- 按钮位置：待补充
- 发布前校验：待补充
- 二次确认弹窗：待补充
- 成功状态：待补充
- 失败状态：待补充

## 人工接管记录

| 场景 | 页面提示 | Agent 行为 | 用户动作 |
|---|---|---|---|
| 登录/扫码 | 待补充 | 暂停 | 用户登录后回复“继续” |
| 验证码/人机校验 | 待补充 | 暂停 | 用户完成校验后回复“继续” |
| 账号/资质异常 | 待补充 | 暂停并说明 | 用户自行处理 |

## 稳定发布路径

待补充为可执行步骤：

1. 打开固定入口。
2. 确认进入图文创作页。
3. 上传图片。
4. 填写标题。
5. 填写正文与话题。
6. 设置封面。
7. 询问并设置立即/定时发布。
8. 发布前确认。
9. 点击发布并记录结果。
