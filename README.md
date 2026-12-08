# 蛋挞一键中性灰插件

## 下载与安装

**[下载 Windows x64 安装包（v1.18.0 · 极速优化版）](https://github.com/dantaphotograph-ux/danta-photoshop-plugin/releases/download/v1.18.0/Danta-Photoshop-Plugin-1.18.0-Windows-x64.ccx)**

适用环境：Windows x64、Adobe Photoshop 25.0 或更高版本。请先安装 Adobe Creative Cloud 桌面应用。

1. **下载。** 点击上方链接保存 `.ccx` 文件。也可以打开[最新发布页](https://github.com/dantaphotograph-ux/danta-photoshop-plugin/releases/latest)，展开 **Assets（资源）**，选择以 `.ccx` 结尾的安装包。
2. **安装。** 双击下载好的 `.ccx` 文件。Creative Cloud 会弹出安装窗口。核对插件名称后点击「安装」，按提示完成授权。
3. **打开。** 启动 Photoshop，在顶部「增效工具（Plugins）」菜单中选择「蛋挞一键中性灰插件」。如果安装时 Photoshop 已经打开，保存工作并重启 Photoshop 后再查看。

首次使用时，打开照片，用套索圈出要处理的区域，在插件面板中选择「微观匀光」或「光影强化」并点击生成。可通过新图层的不透明度调整力度。

---

## v1.18.0 更新与性能优化内容

本版本针对原生 C++ 核心与 Photoshop UXP 读写管线做了全面重构，**保持像素输出结果与原版完全一致（8 位 / 16 位实测 0 像素误差）**，大幅缩短大选区等待时间：

1. **C++ 原生多线程并行计算**
   - 接入 Windows 原生线程池（`CreateThreadpoolWork`），对均值/梯度积分图建表、皮肤引导图、微观匀光与光影强化两趟核心计算全面按行并行（最高 8 线程），同时开启 `/GL` / `/LTCG` / `/arch:AVX2` 编译优化。
2. **消除每块上百 MB 重复内存分配与算法热路径重构**
   - 引入 `thread_local Workspace` 复用所有中间积分表与浮点缓冲，消除图块间频繁内存申请与清零开销；
   - 重排积分表内存布局（`LumSupport` / `ChromaEntry` / `GradEntry`）提升缓存命中率，合并同半径盒滤波查询并拆出无边界检查的内区快路径，预计算平滑斜坡倒数常数。
3. **JS ↔ C++ 零拷贝原生格式直传**
   - `TartTone.uxpaddon` 新增 `measureRaw` / `renderRaw` / `hasCoverage` 接口，直接处理 Photoshop 返回的原始 `Uint8Array` / `Uint16Array` 图像与单通道选区数据；
   - 彻底移除 JS 侧每块数十万次的选区闭包循环、`Float32Array.from` 浮点翻倍转换，以及入口处千万次多余校验循环。
4. **分块策略与 Photoshop IPC 流水线升级**
   - 常规人像选区（`<= 1280×1280` 且扩边在 `2688×2688` 内）改为**单次整块完成**，消除图块间 Halo 重叠废功；更大选区默认分块由 `512px` 扩大至 **`1024px`**，大幅减少 Photoshop IPC 往返次数。
   - 选区蒙版开头单次读取复用（超限大图自动回退分块），`lighting` 模式单块复用像素缓存不再读两遍，自动跳过不规则套索选区中的纯黑空角块，并对多块读写做异步预取与回写流水线并发。

---

**双击后没有弹出安装窗口？** 先打开 Creative Cloud 桌面应用，在「管理插件」中查看安装状态。若仍未安装，请参阅 [Adobe 的 CCX 安装与故障排查说明](https://developer.adobe.com/uxp/guides/how-to/distribution/install/)。
