<p align="center">
  <a href="https://github.com/thegirlfarawaytown/thegirlfarawaytown"><img src="assets/banner.svg" alt="thegirlfarawaytown — 腾讯云专有云 CVM 与 MariaDB/TDSQL 监控。PROMETHEUS · GRAFANA · DOCKER · ZERO DEPENDENCIES。github.com/thegirlfarawaytown" width="100%"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/since-2020--02-141413?style=flat-square" alt="since 2020-02">
  <img src="https://img.shields.io/badge/license-Apache--2.0-141413?style=flat-square" alt="Apache-2.0">
  <img src="https://img.shields.io/badge/python-3.8%2B-141413?style=flat-square" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/stack-Prometheus_·_Grafana_·_Docker-141413?style=flat-square" alt="Prometheus · Grafana · Docker">
  <a href="https://github.com/thegirlfarawaytown/tce-monitoring"><img src="https://img.shields.io/badge/dependencies-0-d97757?style=flat-square" alt="0 third-party dependencies"></a>
</p>

**把云平台里看不见的指标，收拾成能交付的东西。** 这里放云平台监控相关的实践：把腾讯云专有云（TCE）散落在 API 里的 CVM 与数据库指标，收拢成 Prometheus 能抓、Grafana 能看、告警能响的一套东西。

坚守原则：**零第三方依赖 · 配置全走环境变量 · 一条命令起全栈**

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

---

## 一条链上的五段

私有云监控的常态是：指标在 API 里、面板在别处、配置散在几台机器的环境变量里。这套东西想做的，是把它们拧成一件——每一段都能单独跑，也都能一条命令一起起来。

不是五个各管一段的组件，是同一条链上的**五段**：

1. **采集**（`cvm_exporter` / `db_exporter`）—— 把云平台 5 分钟粒度的监控点，拧成 Prometheus 认识的格式
2. **存储**（Prometheus）—— 60 秒抓一次，标准 TSDB，双 job 分开存
3. **呈现**（Grafana）—— 三块预置仪表盘，数据源用模板变量，导入即用不挑环境
4. **告警**（`alerts.yml`）—— exporter 挂了、抓取慢了、数据陈旧了、机器打满了，各有各的规则
5. **交付**（Docker · PyPI）—— 一条命令起全栈；`pip install -e .` 拿到两个命令行工具，`tce-cvm-exporter` 与 `tce-db-exporter`

---

## 仓库索引

当前 1 个公开项目：

| 仓库 | 语言 | 一句话 |
|---|---|---|
| [tce-monitoring](https://github.com/thegirlfarawaytown/tce-monitoring) | Python | 腾讯云专有云 CVM 与 MariaDB/TDSQL 监控套件：两个零依赖 exporter + 三块仪表盘 + 告警规则，一条命令起全栈 |
| [thegirlfarawaytown](https://github.com/thegirlfarawaytown/thegirlfarawaytown) | — | 本仓库（主页） |

---

## 协议与统计

| 维度 | 数据 |
|---|---|
| 协议 | Apache-2.0（内置 `tcecloud` SDK 同为 Apache-2.0，版权与许可随目录保留） |
| 语言 | Python 3.8+，核心仅标准库 |
| 技术栈 | Prometheus · Grafana · Docker Compose · PyPI |
| 采集指标 | CVM 7 项 · 数据库 9 项（5 分钟原生粒度） |
| 依赖 | 核心 **0** 个第三方依赖；`tools/` 按需装 `requests`，Remote Write 另需 `python-snappy` + `protobuf` |
| 交付物 | 2 个 exporter 命令行 · 1 套 docker compose 全栈 · 3 块 Grafana 仪表盘 · 1 份告警规则 |
| 形态 | 本地优先：所有配置走环境变量，不硬编码任何云平台域名、凭证或绝对路径 |

<p align="center">
  <sub>thegirlfarawaytown · github.com/thegirlfarawaytown · 云平台监控 · 可复现的采集 · 一条命令的交付</sub>
</p>