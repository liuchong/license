# License.pub

> 开源许可证集合 - 简洁、实用、双语言

🔗 **在线访问**: [https://license.pub](https://license.pub)

## 许可证列表

### 0PL - Zero Public License（零要求公共许可证）

类似 WTFPL，但更文明，适用于正式场合。

- 零要求：不保留任何权利
- 完全自由：复制、修改、分发、闭源皆可
- 无担保：按原样提供

[查看详情](https://license.pub/0pl/)

### 1PL - 1号公共许可证 / One Public License

类似 GPL，具有互惠性（Copyleft）。

- 源代码公开：分发时必须提供源代码
- 传染性：衍生作品必须使用相同许可证
- 专利授权：自动授予专利使用权
- 附加许可机制（第 7 条）：支持通过独立例外条款放宽局部组件或编译产物的互惠范围

[查看详情](https://license.pub/1pl/)

### 1PL 运行时与编译产物例外 / 1PL Runtime Library Exception

依据 1PL 第 7 条发布的配套附加许可，面向编译器、语言工具链与运行时库项目。

- 编译器及运行时库本身改进须按 1PL 开源
- 经合格编译流程生成并打包/链接运行时库的应用（含闭源商业项目）免受互惠传染
- 禁止接入闭源插件篡改编译器中间表示（IR）架空主体互惠

[查看详情](https://license.pub/1pl-runtime-exception/)

## 使用方式

1. 选择适合的许可证
2. 复制许可证文本到项目根目录，命名为 `LICENSE` 或 `LICENSE.txt`
3. 在源代码文件中添加许可证声明（推荐）

## 本地预览

```bash
# 使用 Python 的 HTTP 服务器
python3 -m http.server 8000

# 或使用 Node 的 serve
npx serve
```

## 贡献

欢迎提交 Issue 或 Pull Request 来改进许可证内容或网站。

## 免责声明

这些许可证文本仅供参考，作者不对其法律效力负责。使用前请咨询法律专业人士。

---

Copyright © 0PL/1PL 许可证文本属于公共领域
