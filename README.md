# Laue Studio · 单晶定向

[![LaueStudio.exe 所有公开版本的累计下载次数](https://img.shields.io/github/downloads/zzyzzy2066-collab/LaueStudio-Downloads/LaueStudio.exe.svg?displayAssetName=false&labelColor=112c33&color=087b6b&label=EXE%20%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD)](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases) [![中英文 README 累计浏览量估计值](https://hits.sh/github.com/zzyzzy2066-collab/LaueStudio-Downloads.svg?labelColor=112c33&color=28789b&label=README%20%E6%B5%8F%E8%A7%88%E9%87%8F)](https://hits.sh/github.com/zzyzzy2066-collab/LaueStudio-Downloads/ "按中英文 README 的徽章加载次数估算，包含重复访问")

**中文** · [English guide](README.en.md)　|　[下载 LaueStudio.exe · Windows x64](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases/download/v0.2.0/LaueStudio.exe) · [v0.2.0 发布说明](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/releases/tag/v0.2.0) · [问题反馈](#反馈问题)

从一张背散射劳厄图估计入射束与 **a、b、c 晶轴**的夹角。如果已经知道沿束流的晶向或晶面法线，也可以直接输入指数计算。支持国际空间群号 1–230，提供 530 个晶胞设置条目。

![Laue Studio 中文界面，显示模拟劳厄图、匹配斑点、晶轴偏角和极图](docs/preview.png)

*内置 Pnma 模拟图中，c 轴最接近束流，偏角为 35.47°。紫色箭头标出 c 轴在图面上的方位。*

## 切换语言

点击顶栏 **中文** 或 **English** 即可切换。首次启动时，浏览器语言为中文则显示中文，其他语言显示英文。允许 Cookie 时，浏览器会在本机记住你的选择。切换不会中断计算，也会保留图像、参数、缩放和当前候选解。导出的 PNG 跟随当前界面语言，CSV 列名保持不变。

## 第一次使用

1. 在 64 位 Windows 上下载并双击 **LaueStudio.exe**。无需安装 Python。默认浏览器会打开程序界面，图像和晶胞数据都在本机处理。
2. 程序自动分析一张模拟图。对照下表检查结果，点击右侧任一偏角查看图面方位。极图圆心表示束流方向，外圈为 90°。
3. 关闭所有 Laue Studio 标签页后，程序约 15 秒内自动退出。

| 内置模拟图 | 有效距离 D | 与 a 轴夹角 | 与 b 轴夹角 | 与 c 轴夹角 |
| --- | ---: | ---: | ---: | ---: |
| Pnma（No. 62） | 48.5 mm | 74.7° | 58.9° | 35.5° |

示例晶胞为 a = 5.3 Å、b = 6.1 Å、c = 7.1 Å。表中数值供检查程序使用，实际测量精度需要另行验证。

## 换成自己的晶体

先填「空间群号」，核对「晶胞设置」，输入 a、b、c（Å）及 α、β、γ（°）中可编辑的参数。也可以点「导入 CIF」，选一个只含一个晶胞数据块的文件。程序读取晶胞和空间群，拟合不使用原子坐标。还需要提供下列一种取向信息。

| 已有信息 | 操作 |
| --- | --- |
| 背散射劳厄图 | 选「劳厄图」，拖入完整原图。在「相机与寻峰」核对图幅宽度、束心和有效距离 D，再点「开始定向」。深色斑点需勾选「深色斑点、浅色背景」。 |
| 沿束流的晶向或晶面法线 | 选「已知指数」，选择「晶向」或「晶面法线」，输入三指数 `[u v w]` 或 `(h k l)`，点「计算偏角」。单一指数无法确定绕束流的转角。 |

默认标定适用于 856 × 570 px 的原图，图幅宽 155 mm，束心 (423, 283) px，D 初值 50 mm。换设备、缩放或裁剪后请重新核对标定。程序假设方形像素和平面探测器，探测器与入射束垂直。支持单帧 PNG、JPEG、BMP 和 TIFF，文件上限 32 MB，短边至少 80 px，总像素不超过 1600 万。

## 读懂偏角

- **选择比较对象。**「实空间晶轴」显示 a、b、c，「晶面法线」显示 a\*、b\*、c\*。在六方设置中，`[100]` 沿 a，而 `(100)` 的法线与 a 相差 30°。
- **区分两列读数。**「本组偏角」的三个值来自同一套坐标。「最近等价」逐轴寻找最靠近束流的对称等价方向，不同栏可能指向同一根物理轴线。正负端等价，角度范围为 0°–90°。
- **复核候选。** 若有多个高分解，请比较它们的轴向。只有样品面垂直于束流时，偏角才能直接解释为晶轴与样品面法线的夹角。建议按已知小角度转动样品后复拍验证。图面箭头只给方位，不能直接决定旋钮的转向。
- **导出结果。** 可保存当前视图和偏角 PNG、参数和结果 JSON。劳厄图模式还可导出当前候选的逐点 CSV，`unique_match = 1` 表示该点计入匹配。

## 反馈问题

**这里的讨论和附件对所有人公开。** 请勿上传未发表的劳厄图、CIF、原始数据或完整导出文件。截图和报错文字请先去掉样品编号、个人信息和本地路径。

先在 [Issues](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/issues) 搜索相似问题。若没有，登录 GitHub 后[用中文提交反馈](https://github.com/zzyzzy2066-collab/LaueStudio-Downloads/issues/new?body=%E8%AF%B7%E5%8B%BF%E5%A1%AB%E5%86%99%E6%88%96%E9%99%84%E4%B8%8A%E6%9C%AA%E5%85%AC%E5%BC%80%E7%9A%84%E6%95%B0%E6%8D%AE%E3%80%81%E5%9B%BE%E7%89%87%E3%80%81CIF%E3%80%81%E6%A0%B7%E5%93%81%E7%BC%96%E5%8F%B7%E3%80%81%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF%E6%88%96%E5%90%AB%E6%95%8F%E6%84%9F%E4%BF%A1%E6%81%AF%E7%9A%84%E6%96%87%E4%BB%B6%E8%B7%AF%E5%BE%84%E3%80%82%E8%AF%B7%E5%B0%BD%E9%87%8F%E4%BD%BF%E7%94%A8%E5%86%85%E7%BD%AE%E6%A8%A1%E6%8B%9F%E5%9B%BE%E6%8F%8F%E8%BF%B0%E9%97%AE%E9%A2%98%E3%80%82%0A%0A-%20Laue%20Studio%20%E7%89%88%E6%9C%AC%EF%BC%88%E8%A7%81%E3%80%8C%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E3%80%8D%EF%BC%89%EF%BC%9A%0A-%20Windows%20%E5%92%8C%E6%B5%8F%E8%A7%88%E5%99%A8%E7%89%88%E6%9C%AC%EF%BC%9A%0A-%20%E4%BD%BF%E7%94%A8%E6%A8%A1%E5%BC%8F%E3%80%81%E7%95%8C%E9%9D%A2%E8%AF%AD%E8%A8%80%EF%BC%9A%0A-%20%E5%86%85%E7%BD%AE%E6%A8%A1%E6%8B%9F%E5%9B%BE%E8%83%BD%E5%90%A6%E5%A4%8D%E7%8E%B0%EF%BC%9A%0A%0A%23%23%23%20%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4%0A%0A1.%20%0A%0A%23%23%23%20%E9%A2%84%E6%9C%9F%E7%BB%93%E6%9E%9C%0A%0A%23%23%23%20%E5%AE%9E%E9%99%85%E7%BB%93%E6%9E%9C%E6%88%96%E8%84%B1%E6%95%8F%E5%90%8E%E7%9A%84%E6%8A%A5%E9%94%99%0A)。请注明软件版本（见「使用说明」）、Windows 和浏览器版本、操作步骤、预期与实际结果。尽量用内置模拟图复现。涉及保密数据时，只描述现象。

## 文件校验

v0.2.0 为未签名的 Windows x64 单文件程序，共 59,309,394 字节。可在下载目录用 PowerShell 运行 `Get-FileHash .\LaueStudio.exe -Algorithm SHA256`，与下方 SHA-256 比对。

```text
5434d77db90d8ae2c6d52fbcba395677619ad245f83515e2cb827868ef9ee376
```

运行程序请下载 **LaueStudio.exe**。GitHub 自动生成的 **Source code** 压缩包只包含下载仓库的文档资料。第三方组件说明可在程序的「使用说明」中下载。

## 作者与贡献者

[Ziyi Zhou](https://github.com/zzyzzy2066-collab) · ChatGPT（OpenAI） · Gemini（Google）
