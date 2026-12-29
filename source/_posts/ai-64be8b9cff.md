---
title: "Java News Roundup: TomEE 11, GlassFish, Hardwood, Multik, Jakarta Agentic AI, jHive, Jersey"
date: 2026-12-29 12:04:42
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "This week's Java roundup for December 21st, 2026, features news highlighting: the GA release of Apac"
source_url: "https://www.infoq.com/news/2026/12/java-news-roundup-dec21-2026/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-28T19:00:00.000Z　|　采集：2026-12-29 12:04:42

## 正文

This week's Java roundup for December 21st, 2026, features news highlighting: the GA release of Apache TomEE 11; point releases of Hardwood and Multik; maintenance releases of Micronaut and Keycloak; the first release candidate of Jakarta Agentic AI 1.0; milestone releases of GlassFish 9.0 and Eclipse Jersey 5.0; Quakus support for Bazel; and introducing jHive, a neural network and LLM project.

#### JDK 28

[Build 29](https://github.com/openjdk/jdk/releases/tag/jdk-28%2B29) remains the current build in the JDK 28 [early-access builds](https://jdk.java.net/28/). More details on this release may be found in the [release notes](https://jdk.java.net/28/release-notes).

#### JDK 29

Similarly, [Build 3](https://github.com/openjdk/jdk/releases/tag/jdk-29%2B3) remains the current build in the JDK 29 [early-access builds](https://jdk.java.net/29/). There are no release notes at this time.

For [JDK 28](https://openjdk.org/projects/jdk/28/) and [JDK 29](https://openjdk.org/projects/jdk/29/), developers are encouraged to report bugs via the [Java Bug Database](https://bugreport.java.com/bugreport/).

#### GlassFish

The *fifth milestone release* of [GlassFish](https://glassfish.org/) 9.0.0 delivers bug fixes, dependency upgrades and new features such as: implementations of [Jakarta RESTful Web Services 5.0-M2](https://jakarta.ee/specifications/restful-ws/5.0/) and [Jakarta Faces 5.0-M16](https://jakarta.ee/specifications/faces/5.0/) with [Eclipse Jersey 5.0.0-M2](https://github.com/eclipse-ee4j/jersey/releases/tag/5.0.0-M2-RELEASE) and [Eclipse Mojarra 5.0.0-M16](https://github.com/eclipse-ee4j/mojarra/releases/tag/5.0.0-M16), respectively; a new TCK runner for Jakarta NoSQL; and SSL configuration that now honors the **`key-store`**, **`trust-store`** and **`classname`** attributes specified on the **`ssl`** element defined in the **`protocol`** tag. Further details on this release may be found in the [release notes](https://github.com/eclipse-ee4j/glassfish/releases/tag/9.0.0-M5).

#### Jakarta Agentic AI

The *first release candidate* of [Jakarta Agentic AI](https://jakartaee.github.io/agentic-ai/) 1.0 ships with bug fixes and notable changes such as: an alignment of the TCK with the specification documentation that addresses gaps in test coverage; improved exception handling in the **`[IntakeResource](https://github.com/jakartaee/agentic-ai/blob/main/examples/customer-inquiry-intake/src/main/java/ee/jakarta/examples/ai/agent/inquiryintake/IntakeResource.java)`**, **`[AskResource](https://github.com/jakartaee/agentic-ai/blob/main/examples/ask-agent/src/main/java/ee/jakarta/examples/ai/agent/ask/AskResource.java)`** and **`[BuilderResource](https://github.com/jakartaee/agentic-ai/blob/main/examples/lesson-builder/src/main/java/ee/jakarta/examples/ai/agent/lessonbuilder/BuilderResource.java)`** classes by directly catching an exception thrown from an agent instead of the Jakarta Contexts and Dependency Injection **`[ObserverException](https://jakarta.ee/specifications/cdi/5.0/apidocs/jakarta/enterprise/event/ObserverException.html)`** that only handles checked exceptions; and addition of the three test cases, [shown here](https://github.com/jakartaee/agentic-ai/pull/93), that have been defined, but untested. More details on this release may be found in the [release notes](https://github.com/jakartaee/agentic-ai/releases/tag/1.0.0-RC1).

#### jHive

The [TornadoVM](https://www.tornadovm.org/) team has [introduced](https://www.tornadovm.org/blogs/jhive-a-million-particles-a-neural-network-and-an-llm-in-one-jvm) their neural network and LLM project, [jHive](https://github.com/mikepapadim/jhive/blob/main/README.md), that is a “glowing swarm that everyone in the room shares through a browser.” With a single JDK 25 process, no Python, no cloud APIs and no second services are required. There were approximately 10 releases this past week spanning [version 0.1.0](https://github.com/mikepapadim/jhive/releases/tag/v0.1.0) through [version 0.4.2](https://github.com/mikepapadim/jhive/releases/tag/v0.4.2).

#### Eclipse Jersey

The *second milestone release* of [Eclipse Jersey](https://eclipse-ee4j.github.io/jersey/) 5.0.0, a compatible implementation of the [Jakarta RESTful Web Services](https://jakarta.ee/specifications/restful-ws/) specification, provides bug fixes, dependency upgrades and new features such as: support for multi-value headers with a new **`getHeaderString(String name, String separator)`** method, defined in the **`[MessageHeaderMethods](https://github.com/eclipse-ee4j/jersey/blob/5.0.0-M2-RELEASE/core-common/src/main/java/org/glassfish/jersey/message/internal/MessageHeaderMethods.java)`** class, allows developers to choose how to join repeated header values; and elevation of the **`[@Context](https://jakarta.ee/specifications/restful-ws/5.0/apidocs/jakarta.ws.rs/jakarta/ws/rs/core/Context.html)`** annotation as a CDI qualifier that registers REST types (like **`UriInfo`**, **`HttpHeaders`** and **`SecurityContext`**) for both qualified and unqualified injection. Further details on this release may be found in the [release notes](https://github.com/eclipse-ee4j/jersey/releases/tag/5.0.0-M2-RELEASE).

#### Apache TomEE

The [release](https://www.mail-archive.com/users@tomee.apache.org/msg18377.html) of [Apache TomEE](https://tomee.apache.org/) 11.0.0, supporting Jakarta EE 11, delivers bug fixes, documentation improvements, dependency upgrades and new features such as: resolutions to 38 CVEs; completion of their implementation of the [Jakarta Authorization 3.0](https://jakarta.ee/specifications/authorization/3.0/) specification; and TomEE Plume, the enterprise version, now ships the modular [EclipseLink JPA artifact](https://central.sonatype.com/artifact/org.eclipse.persistence/org.eclipse.persistence.jpa) instead of the **`eclipselink`** Uber-Jar. More details on this release may be found in the [release notes](https://tomee.apache.org/11.0.0-M2/release-notes.html) from the second milestone release.

#### Micronaut

The Micronaut Foundation has [released](https://micronaut.io/2026/12/21/micronaut-framework-5-2-11/) version 5.2.11 of [Micronaut Framework](https://micronaut.io/), based on [Micronaut Core 5.3.3](https://github.com/micronaut-projects/micronaut-core/releases/tag/v5.3.3), features bug fixes and patch updates to the [Micronaut AWS](https://micronaut-projects.github.io/micronaut-aws/latest/guide/), [Micronaut OpenAPI](https://micronaut-projects.github.io/micronaut-openapi/latest/guide/) and [Micronaut Servlet](https://micronaut-projects.github.io/micronaut-servlet/latest/guide/) modules. This release addresses [GHSA-xhx9-jxgp-93w5](https://github.com/micronaut-projects/micronaut-aws/security/advisories/GHSA-xhx9-jxgp-93w5), a vulnerability in the **`[MicronautLambdaAuthenticationFetcher](https://github.com/micronaut-projects/micronaut-aws/blob/5.2.x/function-aws-api-proxy/src/main/java/io/micronaut/function/aws/proxy/security/MicronautLambdaAuthenticationFetcher.java)`** class by which authentication can be bypassed if a request carries no authorizer claims where the fetcher authenticates it as the principal named in the **`x-amzn-oidc-identity`** request header. Further details on this release may be found in the [release notes](https://github.com/micronaut-projects/micronaut-platform/releases/tag/v5.2.11).

#### Quarkus

The Quarkus team has [introduced](https://quarkus.io/blog/quarkus-bazel/) support for [Bazel](https://bazel.build/) that allows developers to build applications with Bazel with live reloads in Quarkus **`dev`** mode. Bazel can reuse previous results if none of the inputs to Quarkus tests have changed. Based on their experiences, the Quarkus team has developed specific rules for developing applications in this [Bazel Rules for Quarkus](https://github.com/quarkusio/quarkus-bazel-rules/blob/main/README.md) repository.

#### Hardwood

Six months after the [release of version 1.0.0](https://www.infoq.com/news/2026/07/hardwood-java-parquet/), the [release](https://www.morling.dev/blog/now-it-writes-too-hardwood-1-1/) of [Hardwood](https://hardwood.dev/latest/) 1.1.0, a parser dedicated to the [Apache Parquet](https://parquet.apache.org/) file format, ships with bug fixes and new features such as: the ability to now write Parquet files; an expansion of data types supported for key lookups with the **`[PqMap](https://github.com/hardwood-hq/hardwood/blob/main/core/src/main/java/dev/hardwood/row/PqMap.java)`** interface; and a performance increase in reading files, e.g., 8.5x for scanning a deeply nested file with the column reader. More details on this release, including breaking changes, may be found in the [release notes](https://github.com/hardwood-hq/hardwood/releases/tag/v1.1.0.Final) and this InfoQ [news story](https://www.infoq.com/news/2026/12/java-parquet-writer/).

#### Multik

Version 0.4.0 of [Multik](https://github.com/Kotlin/multik/blob/develop/README.md), the multidimensional array library for Kotlin, provides bug fixes, documentation improvements and new features such as: the **`toType<O>()`** and **`toType<O>(DataType)`** methods, defined in the **`[NDArray](https://github.com/Kotlin/multik/blob/develop/multik-core/src/commonMain/kotlin/org/jetbrains/kotlinx/multik/ndarray/data/NDArray.kt)`** class, can now convert elements to another instance of the **`[DataType](https://github.com/Kotlin/multik/blob/develop/multik-core/src/commonMain/kotlin/org/jetbrains/kotlinx/multik/ndarray/data/DataType.kt)`** class; and the **`setNumThreads(int)`** and **`getNumThreads()`** methods, defined in the **`[NativeEngine](https://github.com/Kotlin/multik/blob/develop/multik-openblas/src/commonMain/kotlin/org/jetbrains/kotlinx/multik/openblas/NativeEngine.kt)`** class, can now set the number of [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) threads to support multithreading. Further details on this release, including breaking changes, may be found in the [release notes](https://github.com/Kotlin/multik/releases/tag/0.4.0).

#### Keycloak

The [release](https://www.keycloak.org/2026/12/keycloak-2684-released) of [Keycloak](https://www.keycloak.org/) 26.8.4 delivers bug fixes and notable changes such as: resolutions to 18 CVEs; an optimization of the Fine-Grained Admin Permissions (FGAP) groups-query critical path where listing and searching groups via the **`[GroupPolicyProvider](https://www.keycloak.org/docs-api/latest/javadocs/org/keycloak/authorization/policy/provider/group/GroupPolicyProvider.html)`** class was very slow; and an increase of the RSA key size of automatically generated embedded-cache transport certificates from 2048 to 3072 bits. More details on this release may be found in the [release notes](https://github.com/keycloak/keycloak/releases/tag/26.8.4).

## About the Author

#### **Michael Redlich**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/java-news-roundup-dec21-2026/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。