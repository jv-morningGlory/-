# JVM 调优实战题

## 电子借阅预览超时：并发生成和读取大 PDF 推高堆占用

> 档案项目排障演练。业务流程、方法名和文件处理方式来自现有源码。故障表现和验收标准为演练设定，调优方案待压测验证。

### 1. 先讲清楚业务链路

电子借阅审批通过后，系统根据借阅页码和水印配置生成可预览的副本。用户看到的是处理后的文件。项目的 Maven 编译目标为 Java 17，档案模块使用 PDFBox 2.0.26。

| 环节 | 项目里的实现 |
| --- | --- |
| 审批通过 | `ArchiveBorrowBatchInfoServiceImpl` 从已借出的电子借阅记录中提交后台处理任务。 |
| 文件还没生成 | `ArchiveBorrowBatchInfoController.previewPageInfoPdf(pageInfoId)` 检查 `fileProcessed`。未成功时，调用 `processElectronicBorrowPdf` 即时生成，再检查处理结果。 |
| 生成借阅副本 | `ArchiveBorrowPdfServiceImpl.processSingleFile` 打开原文流，调用 `BorrowPdfProcessor.processWithWatermarkText` 按授权页码截取并加水印，写入借阅目录，成功后更新 `page_info`。 |
| 读取借阅副本 | `previewPageInfoPdf` 对已处理文件调用 `readAllBytes()`，用 `ByteArrayResource` 返回给浏览器。 |

### 2. 告警后怎么排查

**演练场景**　集中审批了一批扫描档案，审批结束后多位用户同时打开大 PDF。少量预览超时，同实例的档案列表也明显变慢。先对照预览耗时、后台任务数、文件大小、GC 停顿和数据库耗时。应急时限制大文件生成并发，让已有副本继续提供预览，对暂时无法生成的请求返回处理中或稍后重试。

| 要验证的问题 | 怎么查 | 如何判断 |
| --- | --- | --- |
| 慢在哪一步 | 按 `pageInfoId` 记录是否命中已生成文件，以及原文读取、PDF 加工、落盘、预览传输各段耗时。 | 只有首次预览慢，优先看生成链路。已有副本也慢，则单独看整文件读取、网络传输和 GC 停顿。 |
| GC 有没有影响整个服务 | 对齐同一实例的 GC 日志与预览、列表接口的延迟曲线，比较 GC 后堆占用与空闲时基线。 | 两个接口和长停顿同时抖动，GC 可能放大了延迟。流量下降后堆占用若能回落，优先验证并发分配峰值。 |
| 大对象由哪里分配 | 在测试或可摘流实例上短时采集 JFR。在 JMC 看对象分配视图，按类型与调用栈筛选 `byte[]`。 | 查是否集中在 PDFBox 加载、`ByteArrayOutputStream` 扩容及复制、控制器 `readAllBytes()` 等路径。 |
| 同一文件是否被处理多次 | 对比审批后台任务和预览请求日志，按 `pageInfoId` 查生成起止时间是否重叠。 | 确认有重叠后，再把重复生成列为内存和 CPU 开销的来源。 |

在有 JDK 工具的实例上，将 `1234` 替换为目标 Java 进程的 PID，并确认 `/diag` 有权限和可用空间。

```bash
pid=1234
jcmd "$pid" VM.flags
jcmd "$pid" JFR.start name=borrow-pdf settings=profile duration=60s filename=/diag/borrow-pdf.jfr
```

如果流量回落后堆占用仍居高不下，再考虑在摘流实例上采集 Heap Dump，用 MAT 查哪些对象仍然持有大数组。堆转储影响高，默认会触发 Full GC，文件可能含有档案数据，需在受控环境分析。[JDK 17 jcmd 文档](https://docs.oracle.com/en/java/javase/17/docs/specs/man/jcmd.html)

### 3. 源码里有哪些内存开销

生成副本时，`PDDocument.load(srcPdf)` 要支持 PDF 的随机读取。成品又通过 `doc.save(out)` 写入 `ByteArrayOutputStream`，随后 `out.toByteArray()` 复制出一份供写盘使用的完整数组。预览入口把已落盘的成品再次读成一个完整数组，响应发送期间可能一直持有它。[PDFBox 2.x 内存使用说明](https://pdfbox.apache.org/2.0/faq.html)

以 **40 MiB 的处理后 PDF** 为例，每个正在发送的预览响应至少持有一份约 40 MiB 的文件数组。10 个响应重叠时，仅响应数据就可能占用约 **400 MiB**，还要加上并发生成时 PDFBox 的工作内存和输出缓冲。这个估算可用 JFR 分配栈和并发数核对；只看到很多 `byte[]`，还无法判定有内存泄漏。

### 4. 怎么改，改完看什么

| 调优项 | 方案 | 要验证的行为 |
| --- | --- | --- |
| 预览流式返回 | 对已生成的本地副本使用文件资源（如 `FileSystemResource`），由 Spring 在写响应时读取文件。 | 慢客户端不会让整个文件常驻堆。原有的访问校验、内容类型和浏览器预览行为正常。 |
| 生成直接写输出流 | 给 `BorrowPdfProcessor` 增加接受 `OutputStream` 的处理入口。先写借阅目录下的临时文件，保存并关闭后再移到成品路径，最后更新 `fileProcessed`。 | 移除生成端的整份输出数组。中断或失败后清理临时文件，只有完整写入的副本才可预览。 |
| 控制 PDFBox 缓冲 | 单独对大文件试验 `PDDocument.load(in, MemoryUsageSetting.setupMixed(...))`，把超过内存预算的部分写到可控的临时目录。 | 按并发数统计临时盘空间和 I/O。PDFBox 的缓冲预算只覆盖其管理的缓存，单任务总内存仍要实测。 |
| 限制并发和重复生成 | 审批后台和首次预览共享生成并发上限。按 `pageInfoId` 原子认领生成任务，多实例按共享状态协调。失败时释放认领，让任务可重试。 | 同一文件并发预览只触发一次生成。达到上限时等待或提示处理中，保持原有授权和水印要求。 |

**先固定 G1 和现有堆上限做对照压测。** 优先看改造后每次处理的分配量、并发时峰值堆占用和 GC 暂停。如果堆空间仍不足，再依据压力测试、实例内存上限和本机内存用量评估 `-Xmx`。GC 日志可用下面的滚动配置，投产前确认日志目录可写。[JDK 17 java 命令文档](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html)

```text
-Xlog:gc*,safepoint:file=/logs/gc.log:time,uptime,level,tags:filecount=5,filesize=20M
```

### 5. 怎么验收

- **分开测三种流量。** 已生成副本的并发预览、未生成副本的首次预览、审批生成与首次预览同时发生。改造前后用相同的扫描 PDF、页码范围、并发数和堆上限。
- **性能指标。** 记录预览 P95/P99、档案列表 P99、每秒大数组分配量、峰值堆占用、GC 暂停、后台完成耗时和临时盘峰值。分别统计成功预览和返回「处理中」的数量，避免用更多暂缓请求换出更好的延迟数据。
- **业务正确性。** 核对选页和水印内容，验证重复点击、生成中断重试、借阅过期及无权限访问。成品只能包含授权页面，处理失败应按原有行为报错或重试。

**面试复述**　档案系统电子借阅审批后要生成按授权页码截取并加水印的 PDF，首次预览也可能触发生成。源码里生成和预览都会整文件分配数组。我会用 GC 日志对齐接口卡顿，再用 JFR 验证数组分配位置。改造时先做流式输出和并发限制，再用相同的 PDF 和并发量验证内存峰值、GC 暂停以及预览结果。
