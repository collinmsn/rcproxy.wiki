rcproxy上线1年多，表现相当稳定，但局布设计还有些复杂，特别是为了支持pipeline而使用的heap这个地方很不理想。下面对rcproxy进行重构，主要改进点：
1、去掉pipeline reorder heap
2、支持多连接到后端
主要目标：
使架构更简洁，运行更高效

主要组成部分：
1、client session: 维护一个client连接，每个session由两个goroutine分别负责读和写
2、dispatcher：负责维护路由信息和分发request到不同的backend。为了在更新路由表时做到无锁，dispatcher设计成单routine，所以计算key hash和准备路由表数据都不放到这个goroutine中。
3、server session: 维护到server的连接,也分两个goroutine分别负责读写

处理策略：
1、pipeline: 每个request定义一个waitgroup，request从构造好后就1）丢给dispatcher,2)丢给client session的write queue。write queue的大小，取决于需要支持的pipeline的大小，参考值设置在100。
2、moved和ask，放在write goroutine中处理
3、multi key command: 通过sub commands来处理，parent command保留一个pending command计数，计数减到0汇总结果输出。