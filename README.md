![yunmeng-ai · 机器人、全栈开发与数据建模](./portfolio.png)

你好，我是 **yunmeng-ai**。我用 Python 和 C 做机器人导航，用 TypeScript 开发 Web 应用，也用统计模型研究足球比分。下面挑了三个项目，每个都附了一段可以直接读的测试。

## 重点项目

**[图书馆智能服务机器人](https://github.com/yunmeng-ai/smart-library-robot)**　`Python` `PySide6` `STM32`

从书名查到书架后，如果通道临时被挡住，机器人要多走几步？在模拟地图里，最短路从 2 步变成 4 步，障碍移除后又回到 2 步。另用 [100 张随机地图对照 A* 和 BFS](https://github.com/yunmeng-ai/smart-library-robot/blob/main/tests/test_offline.py#L53-L77)，检查路径长度和可达性。

**[羽毛球教练预约平台](https://github.com/yunmeng-ai/badminton-coach-platform)**　`Next.js` `NestJS` `Prisma` `PostgreSQL`

学员连续点两次支付，会产生两笔记录吗？[重复支付测试](https://github.com/yunmeng-ai/badminton-coach-platform/blob/main/apps/api/src/orders/orders.spec.ts#L870-L892)对同一笔订单连续发起两次模拟付款，验证两次返回的支付编号相同，成功记录只有一条。

**[足球比分概率预测与回测](https://github.com/yunmeng-ai/football-score-models)**　`Python` `Poisson` `Dixon–Coles`

两场比赛同时开球，如何避免用其中一场的赛果预测另一场？[回测按开球时间分组](https://github.com/yunmeng-ai/football-score-models/blob/main/tests/test_backtest.py#L40-L71)，同组比赛使用相同的历史数据。仓库提供 56 场模拟赛果，可复现四种模型配置的对比。

## 生活里的小工具

- **[家常 · 家庭点菜](https://github.com/yunmeng-ai/family-kitchen)**　家人用手机一起点菜，Node.js 服务按份数合并食材用量，保留每次下单时的价格。
- **[原页 · Android 漫画阅读器](https://github.com/yunmeng-ai/android-comic-reader)**　用原生 Java 按需解码 ZIP 和 CBZ 中的图片，最多缓存五页，支持离线阅读。
