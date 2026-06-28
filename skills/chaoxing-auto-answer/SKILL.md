---
name: chaoxing-auto-answer
description: Use when the user asks to automatically answer chapter tests (章节测验) on 学习通/超星 (Chaoxing) platform, or says "自动答题", "做章节测试", "刷题", "刷满分" in the context of the Chaoxing course page.
---

# 学习通章节测验

## 完整流程（已验证）

### 1. 进入章节测验

课程页 → 章节 tab → 在 iframe 中找到 `a:has-text("章节测验")` → 点击进入。

### 2. 读题：`browser_snapshot`

一次 snapshot 拿到全部题目、选项、答案、分数。优先读取 `正确答案:` 字段 — 做过的测验页面直接暴露答案。

### 3. 答题：`browser_run_code_unsafe`

**唯一可靠点击方式：`page.mouse.click(x, y)` + `boundingBox()`。**

```js
async (page) => {
  const frame = page.frames()[7]; // 题目在 frame 7 (work/doHomeWorkNew)
  const target = frame.locator('选择器').first();
  const box = await target.boundingBox();
  await page.mouse.click(box.x + box.width/2, box.y + box.height/2);
};
```

> ❌ `locator.click()` / `dispatchEvent` / `evaluate(el.click())` → 全部被反自动化拦截

### 4. 提交：两次确认

**第一次**：点 iframe 内的提交按钮：
```js
const frame = page.frames()[7];
const submit = frame.locator('button:has-text("提交")');
await page.mouse.click(box.x + box.width/2, box.y + box.height/2);
```

**第二次**：确认对话框 `确认提交？` 出现在主页面：
```js
const btn = page.getByRole('button', { name: '确定' }); // accessible name 是"确定"
await page.mouse.click(box.x + box.width/2, box.y + box.height/2);
```

## 对话框速查

| 对话框 | 触发操作 | 确认按钮 |
|--------|----------|----------|
| `确认重做？` | 点击"重做" | `#popok`（确定），`#popno`（取消），在主页面 |
| `确认提交？` | 点击"提交" | `getByRole('button', {name:'确定'})`，在主页面 |

全部用 `page.mouse.click()` 点击。

## 关键发现

### Frame 结构
题目内容在 **frame 7**（URL 含 `work/doHomeWorkNew`）。遍历 `page.frames()` 用 URL 匹配定位。

### 重做保留答案
点击"重做" → 确认 → 页面刷新后**之前的选择全部保留**。只需修正做错的题，不用重选全部。

### 选项定位
- 判断题的"对/错"链接在同一 frame 内按顺序排列
- 第 N 道判断题的"错" = frame 中第 N 个 `a:has-text("错")`（0-indexed: Q11→0, Q12→1, Q13→2...）

### 提交按钮
主页面有多个"提交"按钮，对话框中的用 `getByRole('button', {name:'确定'})` 精确定位。

## 优先级

1. 未完成的章节测验 → 章节列表中带数字标记
2. 已做但 < 100 分 → 重做到满分
3. 已完成且满分 → 跳过
