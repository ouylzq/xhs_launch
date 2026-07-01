# 小红书发帖定位架构

> 目标：让 OpenClaw/Qclaw 在小红书创作平台上稳定定位控件。核心思路不是依赖单个 XPath/CSS，而是为每个控件维护一组候选定位器，并在点击/输入后用页面状态校验结果。

## 总体原则

每个关键元素都按以下结构维护：

```json
{
  "id": "元素唯一 ID",
  "purpose": "元素用途",
  "page_state": "所属页面状态",
  "priority_locators": [],
  "fallback_locators": [],
  "visual_anchors": [],
  "preconditions": [],
  "action": "click / fill / upload / read",
  "success_checks": [],
  "failure_checks": [],
  "manual_handoff": []
}
```

## 定位优先级

### 1. 语义定位

优先使用不依赖层级的语义信息：

- 可见文本：如 `上传图文`、`发布`、`定时发布`
- Accessibility：`role=tab`、`role=button`、`name=上传图文`
- 表单属性：`placeholder`、`aria-label`、`maxlength`
- 文件上传：`input[type="file"]`

### 2. 稳定结构定位

当语义定位不够时，使用稳定父容器 + 文本/角色：

- 在顶部发布类型 tab 容器内查找文本为 `上传图文` 的子元素
- 在主编辑区内查找 `input[type=file]`
- 在发布设置区域内查找 `定时发布` 相关按钮或 radio

### 3. 用户提供 selector / XPath

用户从 DevTools 复制的 CSS selector 和 XPath 作为 fallback：

- CSS selector 通常优于绝对 XPath。
- 绝对 XPath 只作为最后兜底。
- 使用前必须确认元素可见、文本匹配预期、未 disabled。

### 4. 视觉定位兜底

当 DOM 难以访问或控件被封装时，使用截图/OCR：

- 先定位页面区域，例如顶部 tab 栏、主上传区、右侧设置区。
- 再定位文字中心点，例如 `上传图文`。
- 点击后必须做状态校验，不能只看点击是否成功。

## 操作后校验

每个动作都必须有 success check，避免误点：

- 点击 `上传图文` 后：顶部 `上传图文` 选中，或主区域出现图片上传文案。
- 上传图片后：出现缩略图、图片数量变化、上传进度完成。
- 填写标题后：标题框 value/textContent 等于预期标题。
- 填写正文后：正文编辑器内容包含预期正文片段。
- 设置定时后：页面显示目标发布时间。
- 点击最终发布前：必须停住让用户确认。

## 失败降级

定位失败时按顺序降级：

1. 重新等待页面稳定。
2. 使用下一个语义定位候选。
3. 使用结构定位候选。
4. 使用 CSS selector fallback。
5. 使用 XPath fallback。
6. 使用视觉/OCR 定位。
7. 仍失败则向用户索要截图、HTML 片段、accessibility tree。

## 人工接管边界

以下场景不继续自动化：

- 登录、扫码、短信验证
- 验证码、人机校验、拖拽校验
- 账号异常、风控、发布资质问题
- 页面结构与已记录状态不一致，可能误发
- 最终发布、定时发布确认前

## 当前元素注册表

### publish_tab_image：上传图文标签

用途：从官方发布页/视频默认页切换到图文上传页。

所属状态：`official_publish_video_default`

优先定位：

```text
文本定位：可见文本 == 上传图文
语义定位：role=tab/name=上传图文（待验证）
结构定位：顶部 header-tabs 容器内 span.title 且文本为 上传图文
结构定位：顶部 header-tabs 容器内文本为 上传图文 的元素
```

已观测 HTML：

```html
<span data-v-64eefb81="" class="title">上传图文</span>
```

说明：`class="title"` 可作为结构定位的一部分，但必须结合 `header-tabs` 父容器和文本 `上传图文`；`data-v-64eefb81` 是 Vue scoped CSS 编译属性，可能随构建变化，不建议作为稳定定位器。

已观测 fallback：

```css
#web > div > div > div > div.header > div.header-tabs > div:nth-child(5) > span
```

```xpath
//*[@id="web"]/div/div/div/div[1]/div[1]/div[5]/span
```

成功校验：

- 顶部 `上传图文` 标签处于选中/高亮状态。
- 主区域不再显示红色 `上传视频` 按钮。
- 主区域出现图片上传相关文案或图片上传控件。

失败处理：

- 若仍在视频页，等待后重试一次文本定位。
- 若页面跳到登录/校验/风控，暂停并请求用户手动处理。
- 若结构变化，向用户索要当前截图和 `header-tabs` HTML。

## 后续需要补齐的元素

- `image_upload_area`：图片上传区域。
- `image_file_input`：实际文件上传 input。
- `title_input`：标题输入框。
- `body_editor`：正文编辑器。
- `topic_suggestion`：话题候选项。
- `cover_setting_button`：封面设置入口。
- `schedule_publish_toggle`：定时发布入口。
- `schedule_date_picker`：日期选择器。
- `schedule_time_picker`：时间选择器。
- `final_publish_button`：最终发布按钮。
- `confirm_publish_button`：发布确认弹窗按钮。
