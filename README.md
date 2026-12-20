# License.pub

> 开源许可证集合 - 简洁、实用、双语言

🔗 **在线访问**: [https://license.pub](https://license.pub)

## 许可证列表

### 0PL - Zero Public License（零要求公共许可证）

类似 WTFPL，但更文明，适用于正式场合。

- 零要求：不附加任何条件，不强制保留署名或版权声明
- 完全自由：复制、修改、分发、闭源皆可
- 无担保：按原样提供（中英文同等效力，分歧以中文为准）

[查看详情](https://license.pub/0pl/)

### 1PL - 1号公共许可证 / One Public License

类似 GPL，条款简洁、中英文双语，具有互惠性（Copyleft）。

- 对应源代码公开：分发可执行或目标代码时提供对应源代码（支持随附、网络同源下载或三年书面要约）
- 互惠与豁免边界：衍生作品采用相同许可证；内置**系统库**与**聚合体**豁免，禁止附加进一步限制
- 贡献者最小专利授权：覆盖贡献自身必然侵犯的专利权利要求，豁免防御性反诉
- 30 日治愈期与版本升级：首次违约通知后 30 日内纠正自动永久恢复；支持 `or any later version` 声明
- 附加许可机制（第 7 条）：支持通过独立例外条款放宽局部模块或编译产物的互惠范围

[查看详情](https://license.pub/1pl/)

### 1PL 运行时与编译产物例外 / 1PL Runtime Library Exception

依据 1PL 第 7 条发布的配套附加许可，面向编译器、解释器、语言工具链与运行时库项目。

- 编译器、解释器及运行时库本身改进须按 1PL 开源
- 经合格编译流程生成或直接引用受覆盖运行时库的应用产物（含闭源商业项目）免受互惠传染
- 精准排除编译器内部私有中间表示（Compiler-Internal IR），不误伤公开虚拟机字节码、常规系统链接器、前端打包压缩器及运行期 JIT

[查看详情](https://license.pub/1pl-runtime-exception/)

## 使用方式

1. 选择适合的许可证
2. 复制许可证纯净文本（或下载 `downloads/*.txt`）到项目根目录，命名为 `LICENSE`
3. 在 README、源代码头部和包清单中添加声明（`downloads/1pl-runtime-exception.txt` 建议另存为 `COPYING.RUNTIME`）

推荐 SPDX 自定义引用标识（Annex D）：

- 0PL：`LicenseRef-0PL-1.0`
- 1PL：`LicenseRef-1PL-1.0` / `LicenseRef-1PL-1.0-or-later`
- 运行时例外：`LicenseRef-1PL-Runtime-Exception-1.0`
- `Cargo.toml`：`license-file = "LICENSE"`
- `package.json`：`"license": "SEE LICENSE IN LICENSE"`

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

本网站内容采用 0PL 许可证发布（见根目录 `LICENSE`）。各许可证与例外文本允许原样复制分发；修改本文档以创建其他协议时，须按各文本顶部元声明移除原名称与标识。
