# 小红书发帖 UI 自动化规格

> 目标：给 OpenClaw/Qclaw/本地浏览器 Agent 使用。该文档不是最终脚本，而是把页面识别、元素定位、点击策略、等待条件、人工接管点整理成可实现规格。

## 自动化原则

定位架构详见 `locator-architecture.md`；机器可读的候选定位器示例见 `../examples/locator-registry.json`。

优先级从高到低：

1. **DOM / Accessibility 定位**：优先用稳定文本、role、aria-label、placeholder、input[type=file]、button 文案定位。
2. **结构化 DOM 辅助**：在文本不足时使用邻近文本、父子层级、tab 顺序、可见元素过滤。
3. **视觉定位兜底**：DOM 不稳定或 Shadow DOM/Canvas/组件库隐藏细节时，使用截图识别文字、图标、区域坐标。
4. **人工接管**：登录、验证码、人机校验、风控、账号异常等必须暂停，让用户手动处理。

不要只依赖固定坐标；浏览器缩放、窗口大小、平台改版都会导致坐标失效。

## 页面状态模型

每个页面状态都应记录以下字段：

```json
{
  "state": "page_state_name",
  "url_pattern": "当前页面 URL 或匹配规则",
  "visual_anchors": ["截图中可见文字或图标"],
  "dom_anchors": ["可 query 的文本/role/selector"],
  "entry_action": "进入此状态的动作",
  "next_actions": ["可执行的下一步"],
  "success_condition": "状态确认条件",
  "failure_conditions": ["失败或需人工接管的条件"]
}
```

## 已确认状态：登录态官方发布页 / 视频默认页

### 识别依据

- URL：`https://creator.xiaohongshu.com/publish/publish?source=official` 或相近发布页。
- 视觉锚点：左上角“小红书 / 创作服务平台”。
- 视觉锚点：顶部标签栏包含“上传视频 / 上传图文 / 写长文 / 发播客”。
- 视觉锚点：中间大上传区域有云上传图标和红色“上传视频”按钮。
- 视觉锚点：右上角有账号昵称和“草稿箱(0)”一类草稿箱入口。

### 已观测 DOM 定位

“上传图文”标签：

```html
<span data-v-64eefb81="" class="title">上传图文</span>
```

```css
#web > div > div > div > div.header > div.header-tabs > div:nth-child(5) > span
```

```xpath
//*[@id="web"]/div/div/div/div[1]/div[1]/div[5]/span
```

说明：这是从截图 `截屏2026-07-01 13.40.00.png` 对应页面复制得到的 HTML 片段、CSS selector 和绝对 XPath。推荐策略是 `header-tabs` 容器内查找 `span.title` 且文本为 `上传图文`。`data-v-64eefb81` 是 Vue scoped CSS 编译属性，不建议用于稳定定位。CSS selector 和 XPath 只作 fallback，因为它们依赖 tab 顺序和完整 DOM 层级。

### 仍需补充的 DOM 定位

下次拿到可检查页面时，需要补充：

- “上传图文”标签的 HTML 片段：文本节点、role、class、父级 tab 容器。
- “上传视频”高亮态的 DOM：当前选中 tab 的 class/aria-selected。
- 页面主上传区域的 DOM：上传按钮、文件 input、上传区域容器。

### 建议点击策略

优先 DOM/可访问性：

```text
查找可见文本为“上传图文”的 tab/button/link → 点击 → 等待图文上传区域出现
```

视觉兜底：

```text
在顶部标签栏中定位“上传图文”文字中心点 → 点击 → 等待中间区域不再显示“上传视频”按钮
```

### 成功条件

满足任一项可判定切换成功：

- 顶部“上传图文”处于高亮/选中状态。
- 中间上传区域出现图片上传相关文案或按钮。
- 页面不再显示视频格式说明，如“支持mp4”“视频大小”“视频分辨率”等。

### 失败条件

- 点击后仍停留在“上传视频”页超过合理等待时间。
- 页面跳转登录、验证码、人机校验、风控页。
- 顶部标签栏消失或页面结构与截图明显不一致。

## 已确认状态：图文上传页

来源截图：`截屏2026-07-01 13.45.09.png`

### 识别依据

- 顶部“上传图文”标签高亮。
- 主区域出现图片图标。
- 主区域文案为“上传图片，或将文字生成图片”。
- 主区域出现两个按钮：“上传图片”和“文字配图”。
- 底部说明从视频大小/格式/分辨率变为图片大小、图片格式、图片分辨率。

### 当前已知 DOM

“上传图文”标签在切换后仍观测为：

```html
<span data-v-64eefb81="" class="title">上传图文</span>
```

```xpath
//*[@id="web"]/div/div/div/div[1]/div[1]/div[5]/span
```

该元素可辅助判断 tab 位置，但当前目标流程不是直接上传本地图片，而是点击主区域“文字配图”进入文字生成图片流程。

### 文字配图按钮定位

用户已提供“文字配图”按钮内部文字节点 CSS selector：

```css
#web > div > div > div > div.upload-content > div.upload-wrapper > div > div > div > button.d-button.d-button-default.d-button-with-content.--color-static.bold.--color-bg-fill.--color-text-paragraph.custom-button.white.upload-button.text2image-button > div > span > span > span
```

说明：该 selector 指向按钮内部的 `span` 文本节点，且依赖较长 class 列表和 DOM 层级。推荐稳定策略是：在主上传区域内查找文本为“文字配图”的 button，或查找包含 `text2image-button` class 的 button 后校验文本为“文字配图”。

### 建议下一步定位策略

优先 DOM/可访问性：

```text
查找主上传区域内可见文本为“文字配图”的 button → 点击 → 等待进入文字配图流程
```

结构定位：

```text
查找主上传区域内 button.text2image-button → 校验按钮文本包含“文字配图” → 点击
```

CSS fallback：

```text
使用用户提供的长 CSS selector 定位内部 span → 向上找到最近 button → 校验文本“文字配图” → 点击 button
```

视觉兜底：

```text
在主上传区域中央定位“文字配图”按钮 → 点击 → 等待页面进入文字配图配置/编辑状态
```

### 成功条件

满足任一项可判定点击文字配图成功：

- 页面进入文字配图配置/编辑流程。
- 出现文本输入区、模板/样式选择、生成图片相关控件。
- 原图文上传页主区域消失或变为文字配图工作区。

### 上传图片备用路径

“上传图片”和 `input[type=file]` 不是当前主流程，仅作为备用路径保留。除非用户明确改回本地图片上传，否则不要优先点击“上传图片”。

### 仍需补充的 DOM 定位

- “文字配图”按钮外层 button HTML。
- “文字配图”按钮 Copy selector 是否可缩短为 `button.text2image-button`。
- 点击“文字配图”后的页面截图、URL、核心输入区 HTML。
- 文字配图流程中的文本输入框、模板选择、生成/确认按钮 DOM。

## 已确认状态：文字配图编辑页

来源截图：`截屏2026-07-01 14.05.00.png`

### 识别依据

- 主内容区左上显示“写文字”。
- 页面中央有竖版卡片编辑器。
- 卡片中有提示文案“真诚分享经验或资讯，提个问题也不错”。
- 卡片右侧有“再写一张”。
- 卡片下方有“生成图片”按钮，未输入时可能不可用。

### 文案输入区定位

用户提供 selector：

```css
#web > div > div > div.card-editor-container > div > div.edit-text-item-container > div > div.swiper-wrapper > div.swiper-slide.text-editor-slide.focused.swiper-slide-active > div > div.editor-content.content-mode > div > div > p
```

输入后观测到的 selector 变体：

```css
#web > div > div > div.card-editor-container > div > div.edit-text-item-container > div > div.swiper-wrapper > div.swiper-slide.swiper-slide-active.text-editor-slide.focused > div > div.editor-content.content-mode > div > div > p
```

说明：两个 selector 仅 class 顺序不同，本质都是当前激活 slide 内的文字配图文案输入区，命名为 `text_to_image_editor_input`。它不是最终小红书笔记标题字段。

推荐结构定位：

```text
.card-editor-container 内查找 .swiper-slide-active .editor-content.content-mode p
```

CSS fallback：使用用户提供的长 selector。

### 输入策略

1. 点击 `text_to_image_editor_input`。
2. 输入 `text_to_image_prompt` 或 `text_to_image_cards[0].text`。
3. 校验 `p.textContent` 包含目标文字。
4. 等待“生成图片”按钮从 disabled/浅色变为可点击。
5. 可选校验：页面左下角出现“自动保存于 HH:mm”。

### 生成图片按钮定位

用户提供 selector：

```css
#web > div > div > div.card-editor-container > div > div.edit-text-button-container > div > span
```

说明：该 selector 指向按钮内层 `span`。推荐策略是在 `.edit-text-button-container` 内按文本“生成图片”定位，并点击最近的可点击父容器；如果使用该 selector，也应向上查找可点击父元素再点击。

### 成功条件

- 文案输入区内容等于或包含目标文字。
- “生成图片”按钮可点击。
- 点击生成后进入图片生成中/生成结果状态。

### 仍需补充的 DOM 定位

- `text_to_image_editor_input` 的外层 HTML，确认是否 contenteditable。
- “生成图片”按钮 HTML、selector、disabled 状态。
- “再写一张”按钮 HTML、selector。
- 点击“生成图片”后的生成中、生成成功、生成失败状态。

## 已确认状态：文字配图预览页

来源截图：`截屏2026-07-01 14.20.02.png`

### 识别依据

- 主内容区左上显示“预览图片”。
- 左侧大区域显示生成后的图片预览。
- 右侧出现模板/样式选择区，文案为“选择一个喜欢的卡片”。
- 右侧可见多个模板卡片，如“基础”“边框”“涂鸦”等。
- 底部左侧出现红色“下一步”按钮。

### 下一步按钮定位

用户提供 selector：

```css
#web > div > div > div.image-editor-container > div.overview-footer > button > div > span
```

说明：该 selector 指向按钮内层 `span`。推荐策略是在 `.image-editor-container .overview-footer` 内按文本“下一步”定位，并点击最近的 `button`。

### 点击策略

1. 可选：如果用户指定模板，先在右侧模板区选择对应模板。
2. 默认：保留平台当前选中的模板。
3. 定位并点击“下一步”按钮。
4. 等待进入最终小红书发布编辑页。

### 成功条件

- 页面进入最终发布编辑页。
- 出现最终笔记标题输入框、正文编辑器、发布设置或发布按钮。
- 生成的图片作为待发布图文素材出现在编辑页。

### 仍需补充的 DOM 定位

- 右侧模板卡片 HTML/selector，若需要指定模板。
- 点击“下一步”后的最终发布编辑页截图、标题框、正文框、发布设置 DOM。

## 已确认状态：最终发布编辑页

来源截图：`截屏2026-07-01 19.12.45.png`

### 识别依据

- 页面左侧有“图片编辑”区域，显示生成后的图片缩略图。
- 页面左侧有标题/正文编辑区，标题提示为“填写标题会有更多赞哦”。
- 页面右侧有手机预览。
- 底部有“暂存离开”和红色“发布”按钮。
- 顶部有“笔记预览 / 封面预览”。

### 最终标题输入框定位

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-base > div > div.flex > div.input > div.d-input-wrapper.d-inline-block.c-input_inner > div > input
```

推荐策略：

```text
.publish-page-container 内查找标题输入区域 input，并结合 placeholder/周围文案“填写标题会有更多赞哦”校验
```

输入内容：payload `title`。

成功条件：input value 等于目标标题。

### 最终正文编辑器定位

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-base > div > div.editor-container > div.editor-content > div > div
```

推荐策略：

```text
.publish-page-container .editor-container .editor-content 内查找可编辑区域
```

输入内容：payload `body`，必要时追加 `topics`。

成功条件：正文编辑器 textContent 包含目标正文片段。

### 发布按钮定位

用户提供 selector：

```css
div > div > button.ce-btn.bg-red
```

说明：该 selector 可匹配底部红色发布按钮，也可能在定时发布开启后匹配定时发布确认按钮。必须结合当前模式、按钮文本和所在 footer 上下文校验。点击该按钮是外部可见动作，必须先向用户展示标题、正文、话题、图片预览、发布时间，并取得明确确认。

### 定时发布开关定位

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-settings > div.publish-page-content-settings-content > div.post-time-wrapper > div > div > div > div.custom-switch-switch > div > div > div > span
```

说明：该 selector 指向开关内部 `span`。推荐策略是在 `.publish-page-content-settings` 的 `post-time-wrapper` 内定位定时发布开关，并点击最近的可点击 switch 容器。打开后需要继续学习日期/时间选择器。

### 定时发布按钮

定时发布开启并选择时间后，用户说明真正的定时发布按钮仍为：

```css
div > div > button.ce-btn.bg-red
```

必须先确认定时时间已显示为用户指定值，再请求用户最终确认，最后点击红色按钮。

### 话题候选行为

来源截图：`截屏2026-07-01 19.29.20.png`

在正文编辑器输入 `#` 或话题关键词后，会出现话题候选列表：

- 候选行左侧显示话题名，例如 `#测试话题99`。
- 候选行右侧显示浏览量，例如 `4.3亿浏览`。
- 选择话题后，正文区域出现话题 chip，例如 `#测试话题0921`。

推荐策略：

```text
在正文编辑器输入 # + 话题关键词 → 等待候选列表 → 选择完全匹配或最接近候选 → 校验正文/chip 包含目标话题
```

若候选列表阻塞继续输入，先选择候选或点击正文空白处确认。

用户提供话题候选可点击点示例 selector：

```css
#creator-editor-topic-container > div.item.is-selected > span.name
```

说明：该 selector 指向当前选中候选项的名称。推荐策略是在 `#creator-editor-topic-container` 内查找候选行，按目标话题文本匹配后点击；`.is-selected` 只代表当前高亮状态，不应作为唯一定位条件。

### 仍需补充的 DOM 定位

- 标题 input 的 HTML，确认 placeholder、maxlength。
- 正文编辑器 HTML，确认 contenteditable/富文本结构、换行行为。
- 话题候选列表 DOM、候选行 selector、已选话题 chip selector。
- 封面设置入口：按钮文案、弹窗结构、确认按钮。
- 发布/定时发布成功页或弹窗文案。

## 已确认状态：定时发布时间选择器

来源截图：`截屏2026-07-01 19.28.55.png`

### 识别依据

- 定时发布开关开启。
- 更多设置区域下方出现日期时间选择器浮层。
- 左侧是日历面板，顶部显示月份，例如 `2026年 7月`。
- 右侧是时间选择列，包含小时和分钟。
- 下方显示完整时间，例如 `2026-07-01 20:25`。
- 底部红色按钮显示为“定时发布”。

### 日期时间选择器定位

用户提供 selector：

```css
#web > div > div > div.publish-page-container > div > div > div.publish-page-content > div.publish-page-content-settings > div.publish-page-content-settings-content > div.post-time-wrapper > div.date-picker-container > div > div > div > div.d-datepicker-content
```

推荐策略：

```text
在 .publish-page-content-settings .post-time-wrapper .date-picker-container 内定位 d-datepicker-content
```

### 时间选择策略

1. 打开定时发布开关。
2. 等待日期时间选择器出现。
3. 在日历面板选择目标日期；如目标月份不在当前面板，点击月份切换箭头。
4. 在小时列选择目标小时。
5. 在分钟列选择目标分钟。
6. 校验下方完整时间显示等于用户要求，例如 `YYYY-MM-DD HH:mm`。
7. 汇总内容和定时时间，请用户最终确认。
8. 点击红色“定时发布”按钮。

用户提供的 option 级 selector 示例：

```css
/* 日期单元格示例 */
body > div.d-popover.d-popover-default.post-time-date-picker-popover-class > div > div.d-datepicker-calendar > div.d-datepicker-dates-wrapper > div > div:nth-child(3) > div:nth-child(3) > div.d-datepicker-cell-center > div > span

/* 小时单元格示例 */
body > div.d-popover.d-popover-default.post-time-date-picker-popover-class > div > div.d-timepicker-body > div:nth-child(1) > div:nth-child(22) > span

/* 分钟单元格示例 */
body > div.d-popover.d-popover-default.post-time-date-picker-popover-class > div > div.d-timepicker-body > div:nth-child(3) > div:nth-child(27) > span
```

说明：这些 selector 里的 `nth-child` 只对应当前截图中的具体选项。自动化必须在 `.post-time-date-picker-popover-class` 浮层内按目标文本选择日期、小时、分钟，不要把示例 `nth-child` 当作通用规则。

### 仍需补充的 DOM 定位

- 日期单元格 selector。
- 月份左右箭头 selector。
- 小时选项 selector。
- 分钟选项 selector。
- 选定时间显示框 selector。
- 可选时间范围与平台校验提示。

## 发布前确认

自动化执行到真实发布前必须停住，让用户确认：

- 标题
- 正文
- 话题
- 图片数量与顺序
- 封面
- 立即发布或定时发布时间

用户明确确认后，才能点击最终“发布/定时发布/确认发布”。

## 下一步向用户索要的信息

每次进入新页面后，优先索要：

1. 当前页面截图。
2. 如果 OpenClaw 能取 DOM：当前页面中上传区域、标题框、正文框、发布设置区域的 HTML 片段。
3. 如果能取 accessibility tree：对应控件的 role/name/placeholder。
4. 当前 URL。

有截图但没有 DOM 时，只能先写视觉锚点和人工可读流程；不能声称已有稳定自动化选择器。
