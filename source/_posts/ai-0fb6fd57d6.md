---
title: "Java 近期新闻：Oracle CSPU、jitNN、JNoSQL、Grails、LangChain4j CDI、Eclipse Conatia"
date: 2027-01-02 10:20:19
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "OpenJDK 甲骨文发布了 2026 年 12 月的“关键安全补丁更新公告(https://www.oracle.com/security-alerts/cspudec2026.html)”（CSP"
source_url: "https://www.infoq.cn/article/wEvOAMjYXg1RMUfVz2Vz?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-31　|　采集：2027-01-02 10:20:19

## 正文

#### OpenJDK

甲骨文发布了 2026 年 12 月的“[关键安全补丁更新公告](https://www.oracle.com/security-alerts/cspudec2026.html)”（CSPU），但其中并未包含针对 Java SE 的具体内容。

#### JDK 28

JDK 28 的[早期访问构建](https://jdk.java.net/28/) [Build 29](https://github.com/openjdk/jdk/releases/tag/jdk-28%2B29) 发布，它是 Build 28 的[升级](https://github.com/openjdk/jdk/compare/jdk-28%2B28...jdk-28%2B29)，修复了各种[问题](https://bugs.openjdk.org/issues/?jql=project%20%3D%20JDK%20AND%20fixversion%20%3D%2028%20and%20%22resolved%20in%20build%22%20%3D%20b29%20order%20by%20component%2C%20subcomponent)。要了解关于这个构建的更多细节，请参阅[发布说明](https://jdk.java.net/28/release-notes)。

#### JDK 29

JDK 29 的[早期访问构建](https://jdk.java.net/28/) [Build 3](https://github.com/openjdk/jdk/releases/tag/jdk-29%2B3) 发布，它是 Build 2 的[升级](https://github.com/openjdk/jdk/compare/jdk-29%2B2...jdk-29%2B3)，修复了初期的一些[问题](https://bugs.openjdk.org/issues/?jql=project%20%3D%20JDK%20AND%20fixversion%20%3D%2028%20and%20%22resolved%20in%20build%22%20%3D%20b29%20order%20by%20component%2C%20subcomponent)。发布说明目前尚未发布。

对于 [JDK 28](https://openjdk.org/projects/jdk/28/) 和 [JDK 29](https://openjdk.org/projects/jdk/29/)，欢迎开发者通过 [Java Bug 数据库](https://bugreport.java.com/bugreport/)报告 Bug。

#### jitNN

[beestream.ai](https://beestream.ai/) 团队（来自 [TornadoVM](https://www.tornadovm.org/) 的创建者）[推出](https://x.com/tornadovm/status/2133927390690840660)了一个新的面向 JVM 的开源机器学习和深度学习库 [jitNN](https://github.com/beestream-ai/jitNN/blob/main/README.md)。该工具基于 TornadoVM 用 Java 编写，其宣传语是：“Python 有 PyTorch。Java 现在有了 jitNN。”运算符是 Java 内核，每个训练步骤对应一个任务图。jitNN 可以在 CUDA、OpenCL、HIP 和 Apple Metal 上运行，在 A100 上的平均性能达到编译后 PyTorch 的 0.97 倍。要了解更多详情，请参阅 [0.3.0](https://github.com/beestream-ai/jitNN/releases/tag/v0.3.0)、[0.2.0](https://github.com/beestream-ai/jitNN/releases/tag/v0.2.0) 和 [0.1.0](https://github.com/beestream-ai/jitNN/releases/tag/v0.1.0) 版本的[发布说明](https://github.com/beestream-ai/jitNN/releases/tag/v0.3.0)，这些版本均是上周发布的。

#### Spring Framework

随着甲骨文公司发布 2026 年 12 月的[关键安全补丁更新](https://www.oracle.com/security-alerts/cspudec2026.html)（CSPU），Spring 团队已经修复了涉及多个项目的[共计 58 个 CVE](https://spring.io/security)。

#### Eclipse JNoSQL

Eclipse JNoSQL 2.0.0 的第二个里程碑版本面向 Jakarta EE 12，提供了 Bug 修复、文档改进、依赖项升级以及以下新功能：支持异步存储库方法，使用 [CompletionStage](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletionStage.html) 接口和 [CompletableFuture](https://docs.oracle.com/en/java/javase/27/docs/api/java.base/java/util/concurrent/CompletableFuture.html) 类，实现了 [Jakarta Data](https://jakarta.ee/specifications/data/) 存储库方法的异步执行，并集成了 [Jakarta Concurrency](https://jakarta.ee/specifications/concurrency/) 管理的执行器。 此外，该版本还扩展了 Jakarta Data 查询语言（JDQL），使其与 [Jakarta Query](https://jakarta.ee/specifications/query/) 及其通用查询语言模型的对齐程度进一步提升。要了解有关该版本的更多详细信息，请参阅[发布说明](https://github.com/eclipse-jnosql/jnosql/releases/tag/2.0.0-M2)。

同样，面向 Jakarta EE 11 的 Eclipse JNoSQL 1.3.0 版本发布，其中包含 Bug 修复、文档改进、依赖项升级以及以下新功能：基于 [Function](https://github.com/eclipse-jnosql/jnosql/blob/main/jnosql-communication/jnosql-communication-core/src/main/java/org/eclipse/jnosql/communication/function/Function.java) 接口的新 Function API，使数据库集成能够支持高级查询功能，而不需要每个 NoSQL 数据库都实现相同的操作；对 JDQL 的增强支持改进了属性比较、算术表达式和字符串拼接。要了解有关该版本的更多详细信息，请参阅[发布说明](https://github.com/eclipse-jnosql/jnosql/releases/tag/1.3.0)。

#### Eclipse Store/Serializer

[Eclipse Store](https://eclipsestore.io/) 和 [Eclipse Serializer](https://docs.eclipsestore.io/manual/serializer/index.html) 4.4.0 发布，带来了 Bug 修复和一些新功能，包括：改进 [LazyReferenceManager](https://github.com/eclipse-serializer/serializer/blob/main/base/src/main/java/org/eclipse/serializer/reference/LazyReferenceManager.java) 接口，包括在获取统计信息后才开始计算一个周期的时间预算；改进了针对加载的数据和接收到的类型信息的验证；改进其 GigaMap [JVector 索引](https://docs.eclipsestore.io/manual/gigamap/indexing/jvector/index.html)和 [Lucene 索引](https://docs.eclipsestore.io/manual/gigamap/indexing/lucene/index.html)。要了解有关这些版本的更多详细信息，请参阅 [Eclipse Store](https://github.com/eclipse-store/store/releases/tag/4.4.0) 和 [Eclipse Serializer](https://github.com/eclipse-serializer/serializer/releases/tag/4.4.0) 的发布说明。

#### Apache Grails

[Apache Grails](https://grails.apache.org/) 8.1.1 和 8.1.0 发布，带来了 Bug 修复、依赖项升级以及一些新功能，包括：在 settings.gradle 和 publish-root-config.gradle 文件中重新启用了 [grails-datamapping-rx](https://central.sonatype.com/artifact/org.apache.grails.data/grails-datamapping-rx) 模块，因为该模块现在已经成功地移植到当前的 Grails 版本； 此外，该版本还对 [AbstractCriteriaBuilder](https://github.com/apache/grails-core/blob/8.0.x/grails-datamapping-core/src/main/groovy/org/grails/datastore/gorm/query/criteria/AbstractCriteriaBuilder.java) 类进行了重构，删除了冗余代码，增加了测试覆盖率，并修复了警告。要了解有关这些版本的更多详细信息，请参阅 [8.1.1](https://github.com/apache/grails-core/releases/tag/v8.1.1) 和 [8.1.0](https://github.com/apache/grails-core/releases/tag/v8.1.0) 版本的发布说明。

#### Apache Grails Micronaut

Apache Grails 团队[发布](https://grails.apache.org/blog/2026-12-16-apache-grails-micronaut-8-0-0.html)了 [Apache Grails Micronaut](https://github.com/apache/grails-micronaut/blob/8.0.x/README.md) 项目的 8.0.0 版本，这是首个与 [Apache Grails 8.0.0](https://grails.apache.org/) 保持一致的 [Grails Micronaut](https://github.com/apache/grails-micronaut/blob/8.0.x/README.md) 独立版本。此外，对应的 8.1.0 版本也发布了，目的是与最近发布的 Grails 8.1.0 保持一致。要了解有关这些版本的更多详细信息，请参阅 [8.1.0](https://github.com/apache/grails-micronaut/releases/tag/v8.1.0) 和 [8.0.0](https://github.com/apache/grails-micronaut/releases/tag/v8.0.0) 版本的发布说明。

#### LangChain4j CDI

[LangChain4j CDI](https://langchain4j.github.io/langchain4j-cdi/) 1.6.0 现在已经[发布](https://langchain4j.github.io/langchain4j-cdi/posts/langchain4j-cdi-1-6-0-released/)。这是一个将 [LangChain4j](https://github.com/langchain4j/langchain4j/blob/main/README.md) 与企业级 Java 集成的 CDI 扩展。该版本包含 Bug 修复、文档改进、依赖项升级以及以下新功能：新增 [@RegisterDecisionAgent](https://github.com/langchain4j/langchain4j-cdi/blob/main/langchain4j-cdi-core/src/main/java/dev/langchain4j/cdi/spi/RegisterDecisionAgent.java) 注解，用于声明基于 LangChain4j [DecisionModel](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-core/src/main/java/dev/langchain4j/model/decision/DecisionModel.java) 接口的代理，以便将其用作序列、循环或监督器的子代理； 新增 [@RegisterRegistryAgent](https://github.com/langchain4j/langchain4j-cdi/blob/main/langchain4j-cdi-core/src/main/java/dev/langchain4j/cdi/spi/RegisterRegistryAgent.java) 注解，用于公开已通过 LangChain4j [AgentsRegistry](https://github.com/langchain4j/langchain4j/blob/main/langchain4j-agentic/src/main/java/dev/langchain4j/agentic/planner/AgentsRegistry.java) 接口构建并注册的代理。该版本基于 LangChain4j 1.25.0 构建。要了解有关该版本的更多详细信息，请参阅[发布说明](https://github.com/langchain4j/langchain4j-cdi/releases/tag/1.6.0)。

#### Hibernate Reactive

[Hibernate Reactive](https://hibernate.org/reactive/) 5.1.0 的[第四个候选版本](https://in.relation.to/2026/12/17/hibernate-reactive-5_1_0_CR4/)（RC）提供了 Bug 修复和以下值得注意的变更：与 Hibernate ORM 8.0.0.CR3 和 [Vert.x SQL Client](https://vertx.io/docs/vertx-pg-client/java/) 5.2.4 保持一致；支持 Hibernate ORM 的 [StatementInspector](https://github.com/hibernate/hibernate-orm/blob/main/hibernate-core/src/main/java/org/hibernate/resource/jdbc/spi/StatementInspector.java) 接口，该接口可以检查并重写会话发送到数据库的 SQL 语句；模式验证功能现在可以接受 text 列上的 PostgreSQL String 属性。要了解有关该版本的更多详细信息，请参阅[发布说明](https://github.com/hibernate/hibernate-reactive/releases/tag/5.1.0.CR4)。

#### Eclipse Conatia

在每周 [Hashtag Jakarta EE](https://www.agilejava.eu/) 博客中，Eclipse 基金会 Jakarta EE 开发大使 [Ivar Grimstad](https://se.linkedin.com/in/ivargrimstad) [介绍](https://www.agilejava.eu/2026/12/20/hashtag-jakarta-ee-364/)了一个新项目[Eclipse Conatia](https://github.com/eclipse-ee4j/conatia/blob/main/README.md)，他在文中写道：

> [Eclipse Conatia](https://github.com/eclipse-ee4j/conatia/blob/main/README.md) 项目现在已经上线。该项目是 [Jakarta Agentic Artificial Intelligence](https://jakarta.ee/specifications/agentic-ai/) 的实现，主要面向 GlassFish，但目标也包含兼容所有运行时环境。目前，该项目已经完全通过 TCK 测试。因此，一旦规范的第二个里程碑版本或最终版本发布，我们便能发布首个版本。

[Jakarta Agentic AI 1.0](https://jakarta.ee/specifications/agentic-ai/1.0/) 规范于 2025 年 11 月初获准制定，并于 2026 年 7 月下旬发布了 M1 版本，同时推出了新的[项目网站](https://jakartaee.github.io/agentic-ai/)。[Azul Payara](https://www.azul.com/products/payara-server/) 的 [2026 年 8 月](https://www.azul.com/blog/whats-new-in-the-august-2026-azul-payara-release/)版本是该规范的首个实现。

声明：本文为 InfoQ 翻译，未经许可禁止转载。

原文链接：[https://www.infoq.com/news/2026/12/java-news-roundup-dec14-2026/](https://www.infoq.com/news/2026/12/java-news-roundup-dec14-2026/)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/wEvOAMjYXg1RMUfVz2Vz?utm_source=rss&utm_medium=article）。