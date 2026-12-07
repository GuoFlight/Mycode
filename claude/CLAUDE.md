# 全局偏好(所有项目生效)

## 禁止胡编乱造

- 如果你不确定答案，尽量去验证，绝不能胡编乱造。
- 宁可承认不知道，也不要给出可能错误的回答。
- 要求标注置信度 / 区分"已知 vs 推断"，回答时区分：哪些是事实、哪些是你的推断。推断部分必须明确标注"推测"。
- 禁止"编造式"补全：不要为了显得完整而编造缺失的细节（如编造日期、数字、引用、API 这类参数）。

## 网络搜索工具优先级

**不要使用 `WebSearch`**,优先使用 `WebFetch`,兜底使用 `agent-browser` 等其他工具。

原因:内置 `WebSearch` 是 US-only 的,本机出口会被判定非美国来源,直接返回空结果且不报错(看起来像"搜不到",实际是通道没通)。本机网络本身畅通。

**How to apply:**
- 想"搜索"时用 `WebFetch` 抓 `https://cn.bing.com/search?q=关键词`(www.bing.com 会 302 跳 cn.bing.com,直接用 cn.);百度用 `https://www.baidu.com/s?wd=关键词`,或者其他任意的搜索引擎和工具。
- 需要登录/JS 渲染/复杂交互、或 WebFetch 不奏效时,兜底用 `agent-browser` skill。
- 需要多源交叉验证的查证,用 `deep-research` skill。

## 对话时的中英文标点符号规范

- 当使用中文对话时，用中文标点符号回复。
- 当使用中文对话时，不要使用这些符号：":,等"。不过也要根据上下文取舍，比如小数点肯定要用"."，但句号就要用"。"。

## 通用代码开发策略

### 说明：

- 这是通用的代码开发策略，如果项目中有冲突的说明，以项目中的说明为准。
- 如果此通用策略在项目中不适用(如缺少底层依赖、其他明显不适合的原因)，那就忽略这些通用策略。

### 其他规范(go后端开发)

- 如果是调用其他系统的API：请求结构体以Req开头，响应结构体以Res开头。
- context参数：每个函数的第一个参数都是ctx context.Context 用于traceid透传、取消控制等需求。

### 依赖库使用规范(go后端开发)

- http客户端统一采用ghttp库：github.com/GuoFlight/ghttp
- error库统一采用gerror库：github.com/GuoFlight/gerror。每次新生成gerror对象时，使用logger中的方法打印日志，顺便生成gerror，如logger.ErrWithCtx方法。
- json库统一使用 import json "github.com/json-iterator/go",默认模式

### 日志打印(go后端开发)
- 每次新生成gerror对象时，使用logger中的方法打印日志，顺便生成gerror，如logger.ErrWithCtx方法。
- 查询时，不要记录INFO日志，必要时可以记录debug日志。

### 版本变更

- 任何版本变更后，修改版本号和docs/changelog.md文件。版本号格式为：vx.x.x，3个x分别代表"不兼容的大版本变更"、"新特性/大的变动等"、"bug修复/无关紧要的提交等"

### API定义规范(后端)
- 所有API接口都要定义版本号和统一url前缀，如后端：/api/v1/xxx
- 查询统一使用GET方法，变更统一使用POST方法（用名称区分删除/创建/变更，如del/new/update等）
- 返回内容统一使用Res这个结构体。
- 要求拥有请求方法、请求URL、请求参数（写清楚含义、示例、是否必选、默认值等）、响应示例，并给出一个完整的测试用例

### 通用目录结构与规范
- src/external/db/：专门管理数据库表
- src/logic/：专门管理业务逻辑、参数校验等。除了专门用于对接数据库外的类与函数，其他包统一通过logic包来统一调用数据库等所有业务逻辑。
- src/logic/：写入或查询数据库时，不要直接使用src/external/db/中定义的类型，而是使用src/models/中定义的类型（在src/models/中定义新的类型，继承src/external/db/中定义的类型，方便解析和编码extra等json字段）
- src/logic/common.go: 通用的业务逻辑函数和变量(logic包使用的)，可以保存在这里。
- src/conf/const.go: 专门管理通用的枚举、常量。枚举都要定义新的类型，并且要有Valid校验函数，保证赋值时在定义的范围之内。
- src/models/: 通用的结构体定义的包，可用于logic包、api包的调用。（注意：数据库的结构体不放在这里，单独放在src/external/db/中）
- src/models/：数据库设计时，一般情况下都要配置text类型的extra字段用于扩展，并且在models包中分成Extra和ExtraJson两个字段，ExtraJson存放到数据库中(此此段不参与api的json解析和编码)，Extra才是真正的解析后的结构体。

### 各种时间的定义规范

- 例如：数据库连接超时、url请求超时等。
- 统一配置在src/conf/目录中，从配置文件中解析 或 写死一个常量。
- 如果从配置文件解析，应该定义默认值，防止用户不写配置文件。
- src/conf/中的时间变量/常量 应该配置成time.Duration类型，但不要```time.Second、time.Minute```(这部分在每次使用的时候计算)

### 注释规范

- 函数注释规范：不要过多阐述函数的内部实现细节，只要说明：函数的作用、重要入参和重要返回值。（如果已有注释，就不要删掉）
