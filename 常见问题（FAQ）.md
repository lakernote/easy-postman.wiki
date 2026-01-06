# Script API 参考手册

https://github.com/lakernote/EasyPostman/blob/master/docs/SCRIPT_API_REFERENCE_zh.md

# 集合左侧 Tree 交互

## 🎯 对比表

| 操作 | **Postman 行为** | **当前实现** | **一致性** |
|------|-----------------|-------------|-----------|
| **单击 Request** | 在预览 tab 显示（斜体） | ✅ 在预览 tab 显示（斜体） | ✅ 完全一致 |
| **双击 Request** | 创建/切换固定 tab | ✅ 创建/切换固定 tab | ✅ 完全一致 |
| **单击 Group 文本** | 在预览 tab 显示（斜体） | ✅ 在预览 tab 显示（斜体） | ✅ 完全一致 |
| **单击 Group 展开图标** | 展开/收起子节点 | ✅ 展开/收起子节点 | ✅ 完全一致 |
| **双击 Group** | 创建固定 tab（不展开） | ✅ 创建固定 tab（不展开） | ✅ 完全一致 |
| **预览 tab 复用** | 单击时复用同一个 tab | ✅ 单击时复用同一个 tab | ✅ 完全一致 |
| **预览转固定-双击** | 双击正在预览的项 | ✅ 双击正在预览的项 | ✅ 完全一致 |
| **预览转固定-Send** | 点击 Send 按钮 | ✅ 点击 Send 按钮 | ✅ 完全一致 |

# 分组继承功能

在 Folder（文件夹）级别配置认证和脚本，文件夹内的所有请求可以自动继承这些设置。

## 1. 认证继承

请求设置为 "Inherit auth from parent" 时，自动使用父文件夹的认证（**就近原则**）。

**示例：**
```
FolderA (Basic Auth: user1/pass1)
  ├── FolderB (Bearer Token: token123)
  │   └── Request1 (Inherit) → 使用 token123（就近）
  └── Request2 (Inherit) → 使用 user1/pass1
```

## 2. 前置脚本继承

执行顺序：**外层 Folder → 内层 Folder → Request → 发送请求**

**示例：**
```
FolderA (前置脚本: pm.environment.set("baseUrl", "https://api.example.com"))
  └── FolderB (前置脚本: pm.environment.set("apiKey", "secret"))
      └── Request (前置脚本: console.log("发送请求"))
```
执行顺序：FolderA 脚本 → FolderB 脚本 → Request 脚本 → 发送请求

## 3. 后置脚本继承

执行顺序：**收到响应 → Request → 内层 Folder → 外层 Folder**

**示例：**
```
FolderA (后置脚本: console.log("外层处理"))
  └── Request (后置脚本: pm.test("状态码检查", () => pm.response.to.have.status(200)))
```
执行顺序：收到响应 → Request 脚本 → FolderA 脚本

---

💡 **配置方式**：右键点击文件夹 → 编辑，即可配置认证和脚本

