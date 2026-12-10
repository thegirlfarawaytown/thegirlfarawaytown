<p align="center">
  <a href="https://github.com/thegirlfarawaytown/thegirlfarawaytown"><img src="assets/banner.svg" alt="thegirlfarawaytown — 腾讯云专有云 CVM 与 MariaDB/TDSQL 监控。PROMETHEUS · GRAFANA · DOCKER · ZERO DEPENDENCIES。github.com/thegirlfarawaytown" width="100%"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/since-2020--02-141413?style=flat-square" alt="since 2020-02">
  <img src="https://img.shields.io/badge/license-Apache--2.0-141413?style=flat-square" alt="Apache-2.0">
  <img src="https://img.shields.io/badge/python-3.8%2B-141413?style=flat-square" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/java-8%2B-141413?style=flat-square" alt="Java 8+">
  <img src="https://img.shields.io/badge/stack-Prometheus_·_Grafana_·_Spring_Boot-141413?style=flat-square" alt="Prometheus · Grafana · Spring Boot">
  <a href="https://github.com/thegirlfarawaytown/tce-monitoring"><img src="https://img.shields.io/badge/dependencies-0-d97757?style=flat-square" alt="0 third-party dependencies"></a>
</p>

**把该看见的指标显出来，把不该留痕的数据藏起来。** 这里放四类东西：云平台的监控采集——把腾讯云专有云（TCE）散落在 API 里的 CVM 与数据库指标，收拢成 Prometheus 能抓、Grafana 能看、告警能响的一套；Java 应用里的日志脱敏——让手机号、密码这类字段在落盘之前就被遮住；以及两件补缝隙的小工具——注解式幂等（防重复提交）与离线慢查询分析（把慢日志收敛成 TopN）。

坚守原则：**不改业务代码 · 不引多余依赖 · 一条命令跑起来**

---

## 精选项目

### FIG.01 · [tce-monitoring](https://github.com/thegirlfarawaytown/tce-monitoring)

**腾讯云专有云（TCE）的 CVM 与 MariaDB/TDSQL 监控套件**（**Python · Prometheus · Grafana · Docker Compose**，核心 exporter 零第三方依赖）。

把「指标散在 API 里、面板在别人手里、配置散在几台机器上」这三件事，收成一份能直接跑起来的仓库。

- **两个 exporter，覆盖两类资源**：CVM 侧采 CPU 使用率 / 基础 CPU / CPU 负载 / 内存用量与使用率 / 内外网出带宽共 7 项；数据库侧走 `DescribeDBDetailMetrics` 采 CPU、缓存命中率、磁盘利用率、连接数、IOPS 等 9 项——两边都暴露成 `/metrics`，Prometheus 直接抓，不用写一行采集代码
- **零第三方依赖**：两个 exporter 只用 Python 标准库（`http.server` 起服务、`http.client` 出网、`hashlib` 签名），内置精简版 `tcecloud` SDK 只留 `common` 与 `cvm` / `monitor` / `mariadb` 三个 `v20170312` 模块，27 个文件 1 MB——把一个 485 MB 的原始工作目录收敛成 68 个文件的开源仓库
- **一条命令起全栈**：`docker compose up -d` 同时拉起两个 exporter、Prometheus、Grafana；数据源与三块仪表盘由 `grafana/provisioning` 自动装载，不用手点导入，也不用记数据源该叫什么名字
- **配置不进代码**：端点、地域、凭证、采集间隔、端口全部走 `TCE_*` 环境变量，旧变量名仍兼容——同一份代码能指向任意一套 TCE 环境，仓库里没有一个内网域名或绝对路径
- **仪表盘与告警跟着代码走**：CVM 资源、MariaDB 性能、慢 SQL 三块仪表盘，加上 exporter 存活 / 采集超时 / 数据陈旧 / 实例数变化 / CPU 打满 / 内存告警 / 磁盘告警——全是可版本管理的 JSON 与 YAML，改了就进 diff
- **历史数据补得回来**：`tools/` 带导出与回填两件套，`promtool tsdb create-blocks-from` 离线灌块，或走 Remote Write 在线写入，把过去 48–72 小时的数据补进 Prometheus

<p align="center">
  <a href="https://github.com/thegirlfarawaytown/tce-monitoring"><img src="assets/arch.svg" alt="架构图：腾讯云 CVM / Monitor API 与 MariaDB API 分别由 cvm_exporter:8000 与 db_exporter:8001 采集，写入 Prometheus:9090，再由 Grafana:9091 展示" width="100%"></a>
</p>

### FIG.02 · [log-mask](https://github.com/thegirlfarawaytown/log-mask)

**Java 日志脱敏组件**（**Java 8+ · Logback · Log4j2 · Spring Boot · Maven 多模块**，core 模块不依赖任何日志框架）。

《个人信息保护法》之后，日志里出现明文手机号、身份证、密码已经是合规红线。log-mask 的做法是把脱敏下沉到日志框架的输出层——业务代码照常 `log.info(...)`，遮罩发生在消息真正落盘之前。

- **零侵入**：Spring Boot 引一个 Starter 就行，**不用改 `logback.xml`**；非 Spring Boot 注册三条 `conversionRule` 即可——业务代码一行都不用动
- **多框架覆盖**：Logback 的 `%msg` 转换器、Log4j2 的 `RewritePolicy`、logstash-logback-encoder 的 `ValueMasker` 三条路径都实现了，JSON 结构化日志同样生效
- **四种算法，`hash` 是差异点**：`common` 保留头尾（`138****5678`）、`full` 全遮、`keep-length` 等长、`hash` 输出稳定哈希——同一手机号在 N 条日志里得到同一个哈希，能做链路关联与问题追踪，但拿到日志的人无法还原原文
- **规则四种来源**：字段名关键词、正则、`@Mask` 注解、SPI 自定义，还能按 logger 名限定生效范围，避免误伤正常数字
- **开箱即用**：内置 `password` / `token` / `secret` 等关键词，以及手机号、身份证、银行卡正则，全部预编译复用 `Pattern`，不命中时走快速返回
- **8 个 Maven 模块，边界清晰**：`log-mask-core` 不依赖任何日志框架，可单独当工具库用；框架特定代码只存在于适配模块，新增一个框架支持不影响已有功能

<p align="center">
  <a href="https://github.com/thegirlfarawaytown/log-mask"><img src="assets/card-log-mask.svg" alt="log-mask 效果示意：原始日志 phone=13812345678 password=123456，落盘后变成 phone=138****5678 password=******，业务代码无需改动" width="100%"></a>
</p>

### FIG.03 · [idempotent](https://github.com/thegirlfarawaytown/idempotent)

**Java 注解式幂等组件**（**Java 8+ · Spring Boot · AOP · 内存 / Redis 双存储**，core 模块零第三方依赖）。

用户手抖连点两次「提交」，就下了两单、扣了两次款——这是小团队最常被投诉的 bug 之一。幂等控制要么散在各处手写、要么没人写，idempotent 想让它变成一行注解的事。

- **一行注解接入**：`@Idempotent(key = "#p0", ttl = 10)`，窗口内同一 key 第二次请求直接拦下，转成 409 即可——业务代码只多这一行
- **key 三种写法都支持**：`#p0` 按参数下标、`#args`、`#参数名`，用 SpEL 拼出你要的幂等键；不写则回退到「类名#方法:参数」的默认键
- **成功保留、失败释放**：业务正常结束就保留 key 到 TTL 过期，真正挡住窗口内重复；业务抛异常则立刻释放，让调用方可以重试——这个语义是普通轮子最容易做错的地方
- **内存 / Redis 双实现**：单机用内置 `ConcurrentHashMap`（CAS 抢占 + 惰性过期）；多实例切 `store-type=redis`，底层是 `SET key value NX PX ttl`，分布式原子安全
- **长事务不误判**：`autoRenew` 会在方法执行期间按半 TTL 周期自动续期，避免「执行超过 TTL 就被当成重复请求」
- **12 个测试含真端到端**：`@SpringBootTest` + MockMvc 起完整上下文，验证「同一 orderId 第二次请求 → 409」这条产品承诺真实成立，而不是看起来能跑

### FIG.04 · [slowq](https://github.com/thegirlfarawaytown/slowq)

**离线 SQL 慢查询日志分析器**（**Java 8+ · Maven 多模块 · CLI single-jar**，core 模块零第三方运行时依赖）。

`pt-query-digest` 强但只认 MySQL、要写 Perl；PMM 全但要起一堆容器、面向 DBA。中间的缝隙是：把一个慢日志文件拖进来，三十秒后告诉我哪条 SQL 最该改。

- **归一化（指纹）是核心**：把 `WHERE user_id = 1001` 和 `user_id = 2002` 收敛成同一条模板 `where user_id = ?`，参数值不再把统计打散——不做这一步，TopN 会被参数值稀释到失真
- **自写词法状态机，不拉 SQL parser**：剥注释、单双引号语义区分（反引号是标识符）、`IN (1,2,3)` 折叠成 `IN (?)`、`BETWEEN ? AND ?`、`LIMIT ?`（可配置开关），`core` 至今零第三方运行时依赖
- **指纹稳定可追踪**：`v1:` + 归一化模板的 sha256 前 16 位，带算法版本前缀，升级可迁移
- **实测 6 条脏日志 → 3 个模板**：`orders` 合并 3 条（avg 2415ms）、`audit_log` 合并 1 条（3900ms / 扫描 12 万行）、`posts` 合并 2 条（含 `IN (?)` 与 `limit ?`），直接指出该加索引的是哪条
- **输出两种形态**：控制台 TopN 文本报告（次数 / 累计 / 平均 / 最小 / 最大 / P50 / P95 / P99 / 平均扫描行数 / 原始示例），或 `--json` 交给下游
- **37 个测试，其中 16 个是归一化边界用例**：`''` / `\'` 转义、注释三种写法、LIMIT 开关、数字 vs 标识符不误伤、大小写与空白、`IS NULL`、负数一元符号、子查询不误折叠——归一化正确率就是这个项目的生死线

---

## tce-monitoring · 一条链上的五段

私有云监控的常态是：指标在 API 里、面板在别处、配置散在几台机器的环境变量里。这套东西想做的，是把它们拧成一件——每一段都能单独跑，也都能一条命令一起起来。

不是五个各管一段的组件，是同一条链上的**五段**：

1. **采集**（`cvm_exporter` / `db_exporter`）—— 把云平台 5 分钟粒度的监控点，拧成 Prometheus 认识的格式
2. **存储**（Prometheus）—— 60 秒抓一次，标准 TSDB，双 job 分开存
3. **呈现**（Grafana）—— 三块预置仪表盘，数据源用模板变量，导入即用不挑环境
4. **告警**（`alerts.yml`）—— exporter 挂了、抓取慢了、数据陈旧了、机器打满了，各有各的规则
5. **交付**（Docker · PyPI）—— 一条命令起全栈；`pip install -e .` 拿到两个命令行工具，`tce-cvm-exporter` 与 `tce-db-exporter`

---

## 仓库索引

当前 4 个公开项目：

| 仓库 | 语言 | 一句话 |
|---|---|---|
| [tce-monitoring](https://github.com/thegirlfarawaytown/tce-monitoring) | Python | 腾讯云专有云 CVM 与 MariaDB/TDSQL 监控套件：两个零依赖 exporter + 三块仪表盘 + 告警规则，一条命令起全栈 |
| [log-mask](https://github.com/thegirlfarawaytown/log-mask) | Java | Java 日志脱敏组件：把脱敏下沉到日志框架输出层，业务代码照常 `log.info(...)`，Logback / Log4j2 / JSON 多框架零侵入 |
| [idempotent](https://github.com/thegirlfarawaytown/idempotent) | Java | 注解式幂等组件：`@Idempotent` 一行注解防重复提交，成功保留 / 失败释放，内存与 Redis 双存储 |
| [slowq](https://github.com/thegirlfarawaytown/slowq) | Java | 离线 SQL 慢查询分析：把慢日志归一化成指纹再聚合，6 条脏日志收敛成 3 个可行动的 TopN 模板 |
| [thegirlfarawaytown](https://github.com/thegirlfarawaytown/thegirlfarawaytown) | — | 本仓库（主页） |

---

## 协议与统计

| 维度 | 数据 |
|---|---|
| 项目 | 4 个：`tce-monitoring`（云平台监控）· `log-mask`（日志脱敏）· `idempotent`（幂等控制）· `slowq`（慢查询分析） |
| 协议 | Apache-2.0 ×4（`tce-monitoring` 内置的 `tcecloud` SDK 同为 Apache-2.0，版权与许可随目录保留） |
| 语言 | Python 3.8+ · Java 8+ |
| 技术栈 | Prometheus · Grafana · Docker Compose · Spring Boot · AOP · Spring Data Redis · Logback · Log4j2 · Maven · PyPI |
| 能力面 | CVM 7 项 + 数据库 9 项指标（5 分钟原生粒度）· 4 种脱敏算法 · 4 类规则来源 · 内存/Redis 双幂等存储 · 4 种慢查询聚合分位 |
| 依赖 | 四个项目的核心模块**运行时零第三方依赖**：`tce-monitoring` 只用 Python 标准库，`log-mask-core` / `idempotent-core` / `slowq-core` 连 slf4j 都不依赖（唯一依赖是 test 作用域的 JUnit） |
| 交付物 | 2 个 exporter 命令行 · 1 套 docker compose 全栈 · 3 块 Grafana 仪表盘 · 17 个 Maven 模块 · 60 个单元测试（11 + 12 + 37）· GitHub Actions CI |
| 形态 | 配置走环境变量与 `application.yml`，不硬编码任何云平台域名、凭证或绝对路径 |

<p align="center">
  <sub>thegirlfarawaytown · github.com/thegirlfarawaytown · 云平台监控 · 日志脱敏 · 幂等控制 · 慢查询分析 · 四条都不改业务代码的路</sub>
</p>