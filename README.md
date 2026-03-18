# Apache Ignite 分布式内存计算平台

## 专题培训讲义（完整版）

### 前言

Apache Ignite 是一款以内存为中心的分布式数据库、缓存和计算平台，支持低延迟、高吞吐、可水平扩展的数据服务，广泛用于金融、电商、电信、实时计算等场景。本培训从架构、部署、开发、优化、实战五个维度，系统讲解 Ignite 全栈能力。

---

### 第 1 章 技术定位与应用场景

- [1.1 什么是 Apache Ignite](./docs/ch01/1.1-what-is-apache-ignite.md)
- [1.2 核心优势](./docs/ch01/1.2-core-advantages.md)
- [1.3 典型场景](./docs/ch01/1.3-typical-scenarios.md)

### 第 2 章 架构与核心原理

- [2.1 集群拓扑](./docs/ch02/2.1-cluster-topology.md)
- [2.2 数据分布机制](./docs/ch02/2.2-data-distribution.md)
- [2.3 存储架构](./docs/ch02/2.3-storage-architecture.md)
- [2.4 高可用机制](./docs/ch02/2.4-high-availability.md)

### 第 3 章 环境搭建与集群部署

- [3.1 环境要求](./docs/ch03/3.1-environment-requirements.md)
- [3.2 单机启动](./docs/ch03/3.2-single-node-startup.md)
- [3.3 多节点集群](./docs/ch03/3.3-multi-node-cluster.md)
- [3.4 Docker 快速部署](./docs/ch03/3.4-docker-deployment.md)
- [3.5 常用运维命令](./docs/ch03/3.5-operations-commands.md)

### 第 4 章 缓存与数据网格开发

- [4.1 缓存模式](./docs/ch04/4.1-cache-modes.md)
- [4.2 基础 API](./docs/ch04/4.2-basic-api.md)
- [4.3 过期与淘汰](./docs/ch04/4.3-expiry-eviction.md)
- [4.4 Read-Through / Write-Through](./docs/ch04/4.4-read-write-through.md)

### 第 5 章 分布式 SQL

- [5.1 SQL 支持](./docs/ch05/5.1-sql-support.md)
- [5.2 建表示例](./docs/ch05/5.2-table-creation.md)
- [5.3 索引](./docs/ch05/5.3-indexes.md)
- [5.4 Java 客户端使用 SQL](./docs/ch05/5.4-java-sql-client.md)

### 第 6 章 分布式事务

- [6.1 事务特性](./docs/ch06/6.1-transaction-features.md)
- [6.2 事务代码示例](./docs/ch06/6.2-transaction-examples.md)
- [6.3 适用场景](./docs/ch06/6.3-use-cases.md)

### 第 7 章 分布式计算与服务网格

- [7.1 Compute 任务](./docs/ch07/7.1-compute-tasks.md)
- [7.2 Service Grid](./docs/ch07/7.2-service-grid.md)

### 第 8 章 流处理与实时计算

- [8.1 流处理能力](./docs/ch08/8.1-streaming-capabilities.md)
- [8.2 典型场景](./docs/ch08/8.2-typical-scenarios.md)

### 第 9 章 性能优化

- [9.1 JVM 优化](./docs/ch09/9.1-jvm-optimization.md)
- [9.2 内存配置](./docs/ch09/9.2-memory-configuration.md)
- [9.3 持久化优化](./docs/ch09/9.3-persistence-optimization.md)
- [9.4 业务层优化](./docs/ch09/9.4-business-optimization.md)

### 第 10 章 故障排查

- [10.1 常见问题](./docs/ch10/10.1-common-issues.md)
- [10.2 排查工具](./docs/ch10/10.2-troubleshooting-tools.md)

### 第 11 章 生产最佳实践

- [11.1 生产最佳实践](./docs/ch11/11.1-production-best-practices.md)

### 第 12 章 综合实战案例

- [12.1 实时风控系统](./docs/ch12/12.1-real-time-risk-control.md)
- [12.2 高并发库存系统](./docs/ch12/12.2-high-concurrency-inventory.md)
