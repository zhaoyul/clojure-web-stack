Clojure Web 开发入门: 基于 Ring 的第一原理构建指南

1.0 引言: Clojure 的 Web 开发哲学--组合优于框架

本培训手册旨在为新加入的开发者提供一份结构化的, 基于第一性原理的指南, 引导您使用 Ring 生态系统构建 Web 应用. 在 Clojure 的世界里, 您会发现一种独特的文化, 它推崇" 库优于框架" . 这是因为, 在没有" 杀手级" 官方 Web 框架的土地上, 开发者不仅要成为 Web 应用架构的学生, 更要成为 Web 框架架构的学生. 理解这种自下而上的组合式方法, 是掌握 Clojure Web 开发的基石.

让我们从一个核心洞察开始: 一个 Web 应用的本质, 就是一个多态分发器. 它接收一个 HTTP 请求, 根据其特征(如方法和 URI), 将其分派给相应的处理逻辑, 并返回一个 HTTP 响应. 本指南将向您展示, 如何利用 Clojure 语言的核心特性和精巧的库, 从零开始构建这样一个系统.

框架的角色: 一种工业自动化

在软件开发领域, 我们常常听到" Rails 开发者" , " Django 开发者" 或" Laravel 开发者" 这样的称谓. 这背后反映了一个事实: 框架为不同水平的开发者提供了巨大的价值, 它像一种" 工业自动化" , 帮助开发者规避了从零开始构建系统时所面临的种种复杂性.

* 对于新手, 框架是救生筏. 他们尚不清楚自己知识的边界, 而框架能保护他们免于犯下灾难性的错误, 从而得以在项目中生存下来.
* 对于中级开发者, 框架是生产力工具. 他们具备足够的知识, 但更愿意将精力集中在业务逻辑上, 而非重复解决底层技术问题.
* 对于专家, 框架是他们烂熟于心的工具. 凭借着对框架内部机制, 技巧和" 黑魔法" 的深刻理解, 他们能够让框架在绝大多数情况下都顺从其意志.
* 对于大师, 他们深知" 不造轮子" 的智慧, 但偶尔也会选择亲手打造, 从而开启一个新的技术循环.

框架通过封装行业内的最佳实践和设计模式, 极大地降低了构建复杂应用的门槛.

框架的权衡与代价

然而, 这种便利并非没有代价. 选择一个框架, 本质上是接受了一种形式的" 供应商锁定" , 以换取预期的收益. 这背后隐藏着一系列重要的权衡:

* 固定的核心架构 (Fixed core architecture): 任何框架的核心架构都是固定的. 如果您不喜欢其内置的路由, ORM 或模板引擎, 您无法轻易地将其替换掉. 唯一的选择可能是迁移到一个全新的框架, 并寄希望于这个新框架能满足您当前及未来所有的未知需求.
* 泄漏的抽象 (Leaky abstractions): 框架的设计决策和心智模型会不可避免地渗透到您的应用代码中. 您越是依赖框架及其插件, 您的代码就越是与之紧密绑定. 这背后充满了无数" 兔子洞" , 例如, 您是否遇到过一个表单坚持要求您填写一个您根本没有的" 中间名" ? 这很可能源于框架 ORM 的一个早期默认设置, 如今已深植于对象模型中, 难以更改.
* 维护成本 (Upkeep): 您需要对整个应用负责, 包括为了绕过或适应那些" 泄漏的抽象" 而编写的定制代码. 当框架因安全补丁或新功能而升级时, 确保您的应用及所有插件的 API 兼容性将成为一项严峻的挑战.
* 生产环境专业知识 (Production expertise): 当生产环境出现问题时, 调试工作很快就会演变成对框架内部工作原理的深入探索. 这意味着, 迟早您都需要成为该特定框架的专家.
* 选择的复杂性 (Choices are an expert matter): 尽管主流语言生态通常有一两个" 标杆" 框架, 但备选方案依然繁多. 在众多框架中做出明智选择本身就是一项需要专业知识的任务, 这对于新手来说尤其困难.

Clojure 的方法: 亲手构建, 掌控成败

Clojure 社区选择了另一条道路: 通过组合独立的库来构建应用. 这种方法将控制权和灵活性交还给了开发者. 正如原文所言: " 在 Clojure-land, 你既要亲手堆叠库, 也要亲自掌控成败" .

本手册将引导您理解并实践这一理念. 在本章中, 我们探讨了为何 Clojure 社区偏爱这种组合式方法. 接下来, 我们将深入探讨构成 Clojure Web 技术栈的具体组件及其宏观架构.


--------------------------------------------------------------------------------


2.0 宏观视角: 理解 Clojure Web 技术栈的架构

在深入代码细节之前, 建立一个清晰的系统架构心智模型至关重要. 作为一名合格的" 架构学生" , 您需要理解一个网络请求从进入系统到被我们的业务逻辑处理的完整数据流转过程. 本章将为您提供这样一个宏观视图.

架构分层解析

一个典型的 Clojure Web 应用技术栈可以被看作一个分层的系统, 每一层都扮演着独特的角色, 并将数据转换后传递给下一层.

1. 网络边界 (Network Boundary - 面向公网)
  * 接收来自互联网的原始 HTTPS/HTTP 请求.
2. 公共 Web 服务器 (Public Web Server)
  * 组件: 通常是 Nginx.
  * 职责: 负责 SSL 终止(解密 HTTPS 请求), 并将请求转发到内部应用服务器. 同时, 它也常用于高效地提供静态资源(如 CSS, JavaScript, 图片).
3. 应用服务器 (Application Server)
  * 组件: 通常是 Jetty, 以" 嵌入式" 模式运行.
  * 职责: 接收来自公共 Web 服务器的 HTTP 请求, 并将其解析为 Java Servlet 对象. 它是 Java 世界与 Clojure 世界交互的起点.
4. Ring Jetty 适配器 (ring.adapter.jetty)
  * 角色: 扮演着 Clojure 世界和 Java 世界之间的关键桥梁.
  * 职责: 将底层的 Java HttpServlet 对象转换为符合 Ring 规范的 Clojure 数据结构(哈希映射), 并将业务逻辑返回的 Clojure 响应数据结构转换回 Java 对象, 以便应用服务器能够处理.
5. Ring 规范 (RING SPEC)
  * 角色: Clojure Web 开发的" 通用语" .
  * 定义: 它是一套标准, 精确定义了代表 HTTP 请求(Request)和响应(Response)的 Clojure 哈希映射(hash-maps)的结构和键.
6. Ring 库与业务逻辑 (Ring Libraries & Business Logic)
  * 角色: 应用的核心, 我们构建多态分发器的地方.
  * 职责: 这是开发者编写代码的地方. 我们使用一系列遵循 Ring 规范的库(中间件)和自定义的处理器函数来处理转换后的请求 map, 并生成一个响应 map, 最终完成业务逻辑.

核心组件分析

在这个技术栈中, 有两个组件是理解一切的基础:

* Ring: 它不仅是一个库, 更是 Clojure 生态中规范性的 HTTP 库集合. 由 James Reeves 创建的 Ring 项目及其定义的数据规范, 对整个 Clojure Web 生态系统产生了深远的影响. 掌握 Ring 是理解 Clojure Web 开发的第一步.
* Jetty: 这是 Clojure 社区首选的应用服务器. 它通常以**" 嵌入式模式" **(embedded mode)使用, 即 Jetty 服务器本身被当作一个普通的库依赖, 与我们的应用代码一同打包进一个 JAR 文件中. 这与" 独立模式" (standalone mode)形成对比, 在独立模式下, 应用被打包成 WAR 文件部署到一个独立的 Jetty " 容器" 中. 社区普遍偏爱嵌入式模式, 因为它提供了更简单的部署模型和更强的灵活性.

现在我们已经对宏观架构有了清晰的认识, 下一步将通过动手实践, 来具体感受这些组件是如何协同工作的.


--------------------------------------------------------------------------------


3.0 实践: 从零开始构建一个最小化的 Ring 应用

理论学习之后, 动手实践是巩固理解的最佳方式. 本章的目标是带领您一步步创建一个可以运行的, 最基础的 Ring Web 应用. 这个过程将帮助您验证项目设置, 并初步体验 Ring 的核心工作流程: 接收一个请求, 返回一个响应.

1. 创建项目结构

首先, 我们需要一个最小化的项目目录结构. 在您的项目根目录下, 它应该看起来像这样:

.
├── deps.edn         # 项目依赖配置文件
└── src
    └── first_principles
        └── core.clj     # 应用核心代码


2. 配置项目依赖

接下来, 编辑 deps.edn 文件, 声明项目所需的依赖. 对于这个最小化应用, 我们只需要两个核心库: Clojure 本身和 Ring 的 Jetty 适配器. 我们依赖这些" 标准" 组件, 因为它们为我们处理了复杂的 Java 互操作和 HTTP 协议细节.

{:paths ["src" "classes"]
 :deps  {org.clojure/clojure {:mvn/version "1.11.3"}
         ring/ring-jetty-adapter {:mvn/version "1.12.1"}}}


3. 编写核心代码

现在, 我们在 src/first_principles/core.clj 文件中编写应用代码. 这个应用只有一个 -main 函数作为入口点, 它启动一个 Jetty 服务器, 并提供一个简单的" 处理器函数" .

(ns first_principles.core
  (:require [ring.adapter.jetty :as adapter])
  (:gen-class))

(defn -main
  [& args]
  (adapter/run-jetty
   (fn [request]
     {:status 200
      :headers {"Content-Type" "text/plain;charset=UTF-8"}
      :body (str "echo request: " request)})
   {:port 3000
    :join? false}))


代码解析:

1. adapter/run-jetty: 这是 ring-jetty-adapter 库提供的函数, 用于启动一个嵌入式的 Jetty Web 服务器. 它期望的第一个参数是一个处理器函数, 第二个参数是一个可选的配置 map.
2. 匿名处理器函数 (fn [request] ...): 这是我们应用的核心逻辑. 它是一个简单的函数, 接收一个代表 HTTP 请求的 map (request) 作为参数, 并且必须返回一个代表 HTTP 响应的 map. 在这个例子中, 它将接收到的请求 map 转化为字符串, 并将其作为响应体返回, 实现了一个" 回显" 服务器.
3. 服务器配置 map {:port 3000 ...}: 这是一个普通的 Clojure map, 用于配置 Jetty 服务器. 在这里, 我们指定了服务器监听的端口为 3000, 并将 :join? 设置为 false, 以便服务器在后台线程运行, 不会阻塞我们的 REPL.

4. 编译并运行应用

您可以通过以下两种方式来运行这个应用:

* 方法一: 编译后作为 Java 进程运行
* 在项目根目录的终端中, 首先编译代码, 然后使用 java 命令启动它.
* 这里的 clj -Spath 命令会计算出包含所有项目依赖的完整 Java classpath.
* 方法二: 直接在 REPL 中运行
* 这是一种更具交互性的方式, 非常适合开发阶段.

5. 发送 HTTP 请求并分析输出

当服务器运行后, 打开另一个终端, 使用 curl 命令向其发送一个 HTTP 请求:

$ curl http://localhost:3000


您将看到服务器返回的响应, 其中包含了被" 回显" 的请求 map 的完整内容. 为了便于阅读, 我们将其格式化如下:

echo request: {:ssl-client-cert nil,
               :protocol "HTTP/1.1",
               :remote-addr "127.0.0.1",
               :headers {"accept" "*/*",
                         "user-agent" "curl/8.6.0",
                         "host" "localhost:3000"},
               :server-port 3000,
               :content-length nil,
               :content-type nil,
               :character-encoding nil,
               :uri "/",
               :server-name "localhost",
               :query-string nil,
               :body #object[...],
               :scheme :http,
               :request-method :get}


请仔细观察这个 map 的结构, 它包含了关于请求的所有信息, 如请求方法 (:request-method), URI (:uri), 头信息 (:headers) 等.

这个看似简单的应用背后究竟发生了什么? 在下一章中, 我们将深入 Ring 的内部, 解构这个请求/响应周期.


--------------------------------------------------------------------------------


4.0 深入 Ring 核心: 解构请求/响应周期

上一章我们成功运行了一个最小化的应用, 现在我们将超越" 如何做" , 深入探讨" 为何如此" . 这是理解 Clojure Web 开发的关键洞察. 本章将从第一性原理出发, 解构 Ring 如何作为 Clojure 和底层 Java 服务器之间的桥梁, 并阐释中间件(Middleware)这一强大的组合模式.

Ring 的双重接口角色

ring-jetty-adapter 库扮演着一个双重接口的角色, 它既面向底层的 Java 世界, 也面向我们 Clojure 开发者.

1. 对外部世界的接口 (Interface with the outside world)

Ring 适配器负责与 Java 世界的 Jetty 服务器进行交互. 它将底层的, 面向对象的 Java API 封装起来, 使其对我们透明.

* 从 Java 到 Clojure: 当一个 HTTP 请求到达时, 适配器调用 build-request-map 函数, 将 Java 的 HttpServletRequest 对象中的信息提取出来, 转换成一个符合 Ring 规范的, 纯粹的 Clojure 哈希映射.
* 从 Clojure 到 Java: 当我们的处理器函数返回一个响应 map 后, 适配器会调用 update-servlet-response 函数, 读取这个 map 中的信息(如状态码, 头信息和响应体), 并用它们来更新 Java 的 HttpServletResponse 对象, 最终由 Jetty 服务器发送给客户端.

2. 对 Clojure 开发者的接口 (Interface with us)

Ring 为 Clojure 开发者提供了一种惯用的, 基于数据的编程模型. 我们操作的不是复杂的对象, 而是简单的, 不可变的 Clojure 数据结构.

* 请求 Map: 如上一章所示, 请求 map 是一个包含了所有 HTTP 请求信息的普通哈希映射.
* 响应 Map: 我们返回的响应 map 结构非常简单, 但必须遵循 Ring 规范. 一个有效的响应 map 包含以下几个关键键:
  * :status (必需): 一个代表 HTTP 状态码的整数 (例如 200, 404).
  * :headers (必需): 一个代表 HTTP 头信息的 map, 其键和值都必须是字符串 (即 {String String}).
  * :body (可选): 响应体, 必须是实现了 ring.core.protocols/StreamableResponseBody 协议的类型(如字符串, 流等).

辅助函数的价值 (Creature Comforts)

随着应用逻辑变得复杂, 手动构造每一个响应 map 会变得非常繁琐和重复. 例如, 一个需要处理多个 URI 的处理器可能看起来像这样:

(defn generic-handler [request]
  (case (:uri request)
    "/"
    {:status 303 :headers {"Location" "/echo"} :body ""}

    "/echo"
    {:status 200 :headers {"Content-Type" "text/plain;charset=UTF-8"}
     :body (str "echo request: " request)}

    "/health-check"
    {:status 200 :headers {"Content-Type" "text/plain;charset=UTF-8"}
     :body "Pong"}

    ;; Default case
    {:status 404 :headers {} :body "Not Found."}))


为了减少重复代码并提供更清晰的语义, 我们可以引入" 辅助函数" . 这些函数封装了创建特定类型响应的通用逻辑. 这正是 ring.util.response 这类 Ring 核心工具库的设计思想.

让我们使用自定义的辅助函数来重构上面的处理器:

;; 定义一些辅助函数
(defn response [body] {:status 200 :headers {} :body body})
(defn not-found [body] {:status 404 :headers {} :body body})
(defn see-other [uri] {:status 303 :headers {"Location" uri} :body ""})
(defn content-type [response type] (assoc-in response [:headers "Content-Type"] type))

;; 重构后的处理器
(defn generic-handler [request]
  (case (:uri request)
    "/" (see-other "/echo")

    "/echo"
    (-> (response (str "echo request: " request))
        (content-type "text/plain;charset=UTF-8"))

    "/health-check"
    (-> (response "Pong")
        (content-type "text/plain;charset=UTF-8"))

    (not-found "Not Found.")))


代码变得更加简洁, 可读, 并且意图更加明确.

剖析中间件 (Middleware) 的核心机制

为何需要中间件?

让我们暂停一下, 思考这为什么重要. 仅有处理器函数是不够的, 因为单个处理器函数应遵循单一职责原则. 许多功能, 我们称之为**" 横切关注点" **, 很难在单个处理器中优雅地实现, 因为它们通常需要应用于多个甚至所有请求. 这些关注点包括:

* 会话 (session) 管理与 Cookie 处理
* 请求参数 (query/form params) 的解析
* 为请求注入共享资源, 如数据库连接
* 统一的日志记录和错误处理
* 基于认证和授权的访问控制
* 将请求路由到特定的处理器
* 对请求或响应进行类型转换(coercing types)
* 内容协商(content negotiation), 确保返回客户端期望的响应类型
* 在某些条件下提前返回(short-circuiting), 例如认证失败

中间件的定义

在 Ring 的世界里, 中间件是一种高阶函数 (Higher-Order Function). 它的定义非常简单: 它是一个接收一个处理器函数作为参数, 并返回一个新的处理器函数的函数.

下面是一个最简单的" 空操作" 中间件, 它什么也不做, 只是将请求原封不动地传递给它所包装的处理器:

(defn wrap-request-barebones-middleware [handler]
  (fn [request]
    (handler request)))


handler 是传入的处理器, 而 (fn [request] ...) 则是返回的那个新的处理器.

逐步推演调用栈

中间件的真正威力在于它们可以像洋葱一样层层包裹. 理解一个由多个中间件组成的调用栈是如何工作的至关重要. 假设我们有这样一个调用:

((middleware-2 (middleware-1 handler-fn)) request-map)

让我们使用" 函数替换" 原则来逐步推演它的求值过程, 以彻底揭开其神秘面纱:

1. 抽象求值过程:

* 首先, 内层 (middleware-1 handler-fn) 被求值. middleware-1 接收 handler-fn 并返回一个新的处理器函数, 我们称之为 handler-fn'.
* 此时, 表达式变为: ((middleware-2 handler-fn') request-map)
* 接着, 外层 (middleware-2 handler-fn') 被求值. middleware-2 接收 handler-fn' 并返回又一个新的处理器函数, 我们称之为 handler-fn''.
* 此时, 表达式变为: (handler-fn'' request-map)
* 最后, 这个最终的处理器 handler-fn'' 被调用, 并传入 request-map, 最终返回一个响应 map.

2. 具体求值过程(以空操作中间件为例):

假设 middleware-1 和 middleware-2 都是我们的 wrap-request-barebones-middleware.

* 初始表达式: ((wrap-request-barebones-middleware (wrap-request-barebones-middleware handler-fn)) request-map)
* 步骤一: 替换内层中间件的函数体 (wrap-request-barebones-middleware handler-fn) 变为 (fn [request] (handler-fn request)). 由于这等价于 handler-fn 本身(这被称为 eta-reduction), 为了简化, 我们直接用 handler-fn 替换.  表达式变为: ((wrap-request-barebones-middleware handler-fn) request-map)
* 步骤二: 替换外层中间件的函数体 同理, (wrap-request-barebones-middleware handler-fn) 变为 (fn [request] (handler-fn request)).  表达式变为: ((fn [request] (handler-fn request)) request-map)
* 步骤三: 最终调用 将 request-map 应用于最外层的匿名函数, 这最终会调用 (handler-fn request-map), 返回我们期望的响应.

在这个过程中, 请求数据会" 穿过" 每一层中间件, 到达最内层的处理器; 然后, 处理器生成的响应数据会沿着相反的方向" 返回" , 穿过每一层中间件. 这使得每一层中间件都有机会在请求到达处理器之前对其进行修改, 或者在响应返回给客户端之前对其进行修改.

我们已经理解了 Ring 的请求/响应模型和强大的中间件机制. 然而, Ring 自身并未提供路由功能, 这正是我们下一章将要探讨的核心主题.


--------------------------------------------------------------------------------


5.0 实现路由: 构建多态分发器

路由是任何 Web 应用中都至关重要的一环, 它负责检查传入的请求, 并将其分发给相应的处理逻辑. Ring 项目刻意不包含路由功能, 因为它专注于提供一个纯粹的 HTTP 抽象层. 这种设计决策催生了 Clojure 社区中多种优秀的路由库, 如 Compojure 和 Reitit. 本章, 我们将从第一性原理出发, 构建一个最基础但功能完备的路由器.

回顾现有处理器的局限性

让我们再次审视上一章中基于 case 语句的处理器:

(defn generic-handler [request]
  (case (:uri request)
    "/"             (see-other "/echo")
    "/echo"         (-> (response (str "echo request: " request)) (content-type "text/plain;charset=UTF-8"))
    "/health-check" (-> (response "Pong") (content-type "text/plain;charset=UTF-8"))
    (not-found "Not Found.")))


这个处理器存在明显局限: 它只能基于请求的 :uri 键进行分发, 无法区分不同的 HTTP 方法(如 GET, POST). 如果想增加对请求方法的判断, case 语句会变得越来越复杂和臃肿, 不易扩展.

引入  实现多态分发

这是 Clojure 哲学在实践中的一个完美体现. 与其立即引入一个专门的路由库, 我们不如先利用语言本身提供的强大, 通用的工具. Clojure 的多方法(multimethods)机制, 通过 defmulti 和 defmethod 实现, 是构建一个开放式, 可扩展的多态分发器的理想工具.

让我们重构 generic-handler, 将其转换为一个多方法:

1. 定义多方法 (defmulti): 我们首先定义一个名为 generic-handler 的多方法. 它的分发函数会从请求 map 中提取 :request-method 和 :uri, 并将它们组合成一个向量(如 [:get "/health-check"])作为分发值.
2. 定义具体实现 (defmethod): 接着, 我们使用 defmethod 为不同的分发值提供具体的实现. 我们还为所有未匹配的情况提供了一个 :default 实现.

(defmulti generic-handler
  (fn [{:keys [request-method uri] :as _request}]
    [request-method uri]))

;; 为所有未匹配的请求提供默认的 404 响应
(defmethod generic-handler :default [_request]
  (not-found "Not Found."))

;; 为 GET /health-check 提供实现
(defmethod generic-handler [:get "/health-check"] [_request]
  (-> (response "Pong")
      (content-type "text/plain;charset=UTF-8")))

;; 一个辅助函数来处理 echo 逻辑
(defn- echo [request]
  (-> (response (format "%s: %s \n"
                        (:request-method request)
                        (:uri request)))
      (content-type "text/plain;charset=UTF-8")))

;; 为多个 HTTP 方法的 /echo 路径提供实现
(defmethod generic-handler [:get "/echo"] [request]
  (echo request))

(defmethod generic-handler [:post "/echo"] [request]
  (echo request))

(defmethod generic-handler [:put "/echo"] [request]
  (echo request))

(defmethod generic-handler [:delete "/echo"] [request]
  (echo request))

;; 在 -main 函数中像之前一样使用 generic-handler
(defn -main [& _args]
  (adapter/run-jetty generic-handler
   {:port 3000 :join? false}))


这种方法的灵活性和可扩展性远超 case 语句. 我们可以基于请求的任意信息(如 headers, query params 等)来生成分发值, 从而实现极其复杂的路由逻辑, 同时保持代码的清晰和模块化.

路由的本质

这个" 穷人版路由器" 完美地体现了多态分发器的核心思想. 它接收一个请求, 根据请求的特征将其派发给不同的处理函数. 有了像 Ring 这样的健壮 HTTP 抽象层, 再加上一个灵活的路由机制, 我们就拥有了构建任何复杂 Web 应用所需的基础.

至此, 我们已经掌握了构建一个基本 Clojure Web 应用所需的核心概念: HTTP 处理, 中间件和路由. 现在, 是时候了解如何将这些知识应用到实际项目中, 并探索更广阔的生态系统了.


--------------------------------------------------------------------------------


6.0 后续步骤与学习资源

恭喜您! 我们已经一起走过了从 Clojure Web 开发的哲学理念到动手实践的全过程. 我们从第一性原理出发, 理解了 Ring 的核心机制, 中间件模式以及路由的本质. 本章旨在为您提供一个清晰的学习路径图和一系列高质量的学习资源, 帮助您从入门走向精通.

起步建议: 站在巨人的肩膀上

对于初学者, 最核心的建议是: 不要一开始就试图" 造轮子" . 相反, 应该从一个稳定且经过社区验证的技术栈组合开始. 以下是一个推荐的经典组合:

Ring + Jetty + Compojure + Hiccup + next-jdbc

* Ring & Jetty: 我们已经深入探讨过, 是 HTTP 处理的基础.
* Compojure: 一个成熟且易于上手的路由库.
* Hiccup: 一个用 Clojure 数据结构(向量)来表示 HTML 的库, 非常直观和强大.
* next-jdbc: 一个现代的, 易于使用的 JDBC 库, 用于与关系型数据库交互.

为了增强前端的交互性, 您可以轻松地将 HTMX 集成进来. 这个组合足以构建功能完善的传统多页面 Web 应用, 并且在需要时, 其中的任何一个组件都可以被替换掉.

精选学习资源

以下资源均经过筛选, 可以帮助您在不同阶段深化学习.

快速入门示例

* Eric Normand 的教程: "Learn to build a Clojure Web App" - 一份非常实用的教程, 涵盖了许多日常 Web 开发中的技巧和技术, 可以看作是本手册在实践层面的一个很好的补充.
* Wix Engineering 技术演讲: 观看 Nir Rubinstein 的现场编码演示, 他会引导您了解 Clojure Web 开发的工作流程, 并与主流的面向对象方法进行比较.

动手实践项目

* Sean Corfield 的示例应用:  - 一个优秀的演示项目, 可以帮助您理解真实世界中的项目结构.
* usermanager-first-principles: 本文作者后续创建的一个配套项目, 是 usermanager-example 的精简版, 直接基于本指南的概念构建, 是绝佳的实践材料.
* Andrey Fadeev 的视频教程系列: "Building a real-world Clojure application from SCRATCH" - 通过观看专家编码, 学习真实世界中的开发工作流.
* Parens of the Dead: 一个以僵尸游戏为主题的截屏视频系列, 由两位 Clojure 专家从零开始构建应用, 充满了清晰的解释和有趣的互动.

优质付费课程与书籍 (付费资源)

* Eric Normand 的视频课程: 提供关于 Ring 库等主题的深入, 扎实的教学.
* Jacek Shae 的课程: 涵盖了多种 Clojure Web 技术栈, 尤其适合全栈 Clojure/ClojureScript 开发.
* <Web development in Clojure>一书: 使用一个名为 Luminus 的" 开箱即用" 技术栈进行教学.

前沿技术栈与工具

当您准备好探索更现代, 更集成的方案时, 可以关注以下" 开箱即用" 的生产级技术栈:

* kit-clj
* biffweb
* edge

这些项目提供了带有完整文档的, 从快速启动到生产部署的完整解决方案. 您也可以查阅 Clojure-doc 网站的 Web 开发生态页面获取更全面的信息和相关比较文章.

最终总结

您已经踏上了 Clojure Web 开发的精彩旅程. 希望本手册为您打下了坚实的基础. 请保持学习的热情, 不断实践和探索. 原文作者预告, 可能会在未来的" 第二禅思" (Meditation Two)中探讨更深入的主题--"Getting Pretty Deep In The Woods"(深入丛林). 这预示着前方还有更广阔, 更深刻的知识领域等待着我们去发现. 祝您编码愉快!
