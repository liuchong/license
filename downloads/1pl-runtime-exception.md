# 1PL 运行时与编译产物例外 / 1PL Runtime Library Exception

**Version 1.0, December 2026**

---

## 中文版本

任何人都可以原样复制和分发本例外文本。您也可以修改本文档以创建其他附加许可，但必须移除"1PL"、"1PL 运行时与编译产物例外"、"1PL Runtime Library Exception"以及"license.pub"等全部名称与标识，且不得明示或暗示修改后的文本为本例外。

本《1PL 运行时与编译产物例外》（以下简称"本例外"）是《1号公共许可证 (1PL)》第 7 条所定义的附加许可。它适用于任何包含版权持有人声明、明确指出其受 1PL 约束且同时适用本例外的运行时库、标准库、头文件、宏定义、浏览器/宿主加载器、平台适配文件或生成的支撑产物（以下简称"运行时库"）。

当您使用受 1PL 约束的编译器、解释器或工具链编译或运行应用程序时，工具链可能会将部分运行时库、标准库、加载器或辅助代码并入、内联、导入或链接进输出产物中。本例外的目的，是在保持编译器与运行时库本身开源互惠的前提下，允许非 1PL（包括闭源商业）程序自由使用这些受覆盖的运行时库与目标输出。

### 第 1 条 定义

1.1 **"独立模块"（Independent Module）**指在编译流程结束后需要依赖运行时库才能执行、或调用运行时库所提供接口的文件或模块，但其本身并非基于运行时库源代码的修改或衍生作品。

1.2 **"受保护编译器"（Covered Compiler）**指受 1PL（或版权持有人书面指定之兼容互惠开源许可证，如双重许可情形下的 GPL）约束的编译器、解释器、代码生成器或工具链本体及其修改版本。

1.3 **"兼容开源软件"（Compatible Software）**指其分发、修改与使用条件均允许依据 1PL（或版权持有人依第 1.2 条书面指定之兼容互惠开源许可证）与受保护编译器合法组合的软件。

1.4 **"目标代码"（Target Code）**指编译器为真实或虚拟目标执行环境生成的输出，包括但不限于可执行文件、按公开虚拟机规范生成的字节码（供解释器或运行时 JIT 装载执行）、目标语言源码（如 ECMAScript / JavaScript 模块）、WebAssembly 模块或可装载镜像；但不包括专用于受保护编译器内部优化通道之间传递的私有中间表示（Compiler-Internal IR）或专门用于导出该等内部 IR 的数据结构。

1.5 **"编译流程"（Compilation Process）**指将完全以面向人类编写的源码语言（及/或虚拟机字节码）表达的代码转换为目标代码的过程；该流程在受保护编译器产出目标代码时即告结束。源码生成器、外部预处理器、常规平台链接器与签名工具、前端打包压缩器（bundler / minifier）以及目标虚拟机运行期的解释或 JIT 编译均不计入编译流程。

1.6 **"合格编译流程"（Eligible Compilation Process）**指完全通过受保护编译器单独或配合兼容开源软件完成的编译流程，或者完全未使用任何基于受保护编译器的软件的编译流程。例如，接入非兼容/闭源专有插件来截取或优化受保护编译器内部中间表示（Compiler-Internal IR）的流程，**不属于**合格编译流程。

### 第 2 条 附加许可授予

2.1 在所有由受保护编译器产出的相关目标代码均由合格编译流程生成的前提下（亦涵盖独立模块为未经编译流程的原生目标语言源码或脚本、且未配合不合格编译流程的情形），您获准传播、分发或向公众提供由受本例外覆盖的运行时库与独立模块组合（包括静态/动态链接、模块导入、打包嵌入或内联展开）而成的整体产物，即便此类行为在其他情形下会违反 1PL 第 3 条的互惠条款。

2.2 您可以依据您自行选择的任何许可条款（包括专有/闭源商业许可）来传播上述组合产物，前提是相关条款不违反独立模块自身的许可条件，且不削弱 1PL 第 4 条（专利终止）与第 5 条（免责声明与责任限制）的效力。

### 第 3 条 不削弱主体互惠义务与语言效力

3.1 本例外仅豁免符合第 2 条条件的组合分发行为中的互惠传染，**不适用于**对受保护编译器本体及运行时库本身源代码的独立修改、衍生与分发——任何对编译器本体或运行时库本身的修改或单独分发，仍完整受 1PL 条款约束。

3.2 本例外的存在不构成任何削弱 1PL 对其他未明确标注适用本例外的第三方模块或衍生作品之互惠效力的推定。

3.3 本例外中英文版本具有同等法律效力；如两者在解释上存在分歧，以中文版本为准。

---

## English Version

Everyone is permitted to copy and distribute verbatim copies of this Exception document. You may modify this document to create another additional permission, provided that all references to "1PL", "1PL 运行时与编译产物例外", "1PL Runtime Library Exception", and "license.pub" are removed, and the modified text does not state or imply that it is this Exception.

This 1PL Runtime Library Exception ("Exception") is an Additional Permission under Article 7 of the One Public License (1PL). It applies to any given file, runtime library, standard library, header, macro, browser/host loader, platform adapter, or generated support artifact (the "Runtime Library") bearing a notice placed by the copyright holder stating that the file is governed by 1PL along with this Exception.

When You use a 1PL-covered compiler, interpreter, or toolchain to compile or run a program, the toolchain may combine, inline, import, or bundle portions of Runtime Libraries with the output. The purpose of this Exception is to allow non-1PL (including proprietary and closed-source commercial) programs to use the covered Runtime Libraries and generated output, while keeping the compiler and Runtime Libraries themselves reciprocal copyleft.

### Article 1 - Definitions

1.1 A file or module is an **"Independent Module"** if it either requires the Runtime Library for execution after a Compilation Process, or makes use of an interface provided by the Runtime Library, but is not otherwise a Derivative Work based on the Runtime Library.

1.2 **"Covered Compiler"** means a compiler, interpreter, code generator, or toolchain governed by 1PL (or a compatible reciprocal open-source license designated in writing by the copyright holder, such as the GPL under a dual license), with or without modifications.

1.3 **"Compatible Software"** means software whose conditions of propagation, modification, and use permit lawful combination with the Covered Compiler in accord with 1PL (or a compatible reciprocal open-source license designated in writing by the copyright holder pursuant to Section 1.2).

1.4 **"Target Code"** refers to output from a compiler for a real or virtual target execution environment, including executables, bytecode conforming to a public virtual-machine specification (for execution by an interpreter or runtime JIT), target-language modules (such as ECMAScript/JavaScript modules), WebAssembly modules, or artifacts suitable for loading or execution. Target Code explicitly excludes any private compiler-internal intermediate representation (Compiler-Internal IR) passed between internal optimization passes of the Covered Compiler, or data structures designed specifically to emit such Compiler-Internal IR.

1.5 The **"Compilation Process"** transforms code entirely represented in non-intermediate languages designed for human-written code (and/or virtual-machine bytecode) into Target Code, and concludes when the Covered Compiler emits the Target Code. Independent source generators, external preprocessors, routine platform linkers and signing tools, frontend bundlers or minifiers, and runtime interpretation or JIT compilation inside a target virtual machine are not considered part of the Compilation Process.

1.6 A Compilation Process is **"Eligible"** if it is done using the Covered Compiler, alone or with Compatible Software, or if it is done without using any work based on the Covered Compiler. For example, using non-compatible or closed-source proprietary plugins to inspect or optimize any Compiler-Internal IR of the Covered Compiler does not qualify as an Eligible Compilation Process.

### Article 2 - Grant of Additional Permission

2.1 Provided that all relevant Target Code produced by the Covered Compiler was generated by Eligible Compilation Processes (which also covers Independent Modules written directly in native target-language source or script without undergoing an ineligible Compilation Process), You have permission to propagate, distribute, or make available to the public a combined work formed by combining (including static/dynamic linking, module importing, bundling, or inlining) the Runtime Library with Independent Modules, even if such propagation would otherwise violate Article 3 of 1PL.

2.2 You may convey such a combination under terms of Your choice (including proprietary commercial terms), consistent with the licensing of the Independent Modules, and without diminishing the effect of Article 4 (patent termination) and Article 5 (disclaimer of warranty and limitation of liability) of 1PL.

### Article 3 - No Weakening of Copyleft and Language

3.1 This Exception applies solely to combined distributions satisfying Article 2. Modifications to, derivations from, and standalone distributions of the Covered Compiler or the Runtime Library itself remain fully governed by 1PL.

3.2 The availability of this Exception does not imply any general presumption that third-party works or modules lacking an explicit notice referencing this Exception are unaffected by the copyleft requirements of 1PL.

3.3 The Chinese and English versions of this Exception have equal legal force; in the event of any discrepancy in interpretation, the Chinese version shall prevail.

---

**License Homepage / 许可证主页**: https://license.pub/1pl-runtime-exception/
