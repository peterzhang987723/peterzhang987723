# 一个超时的程序，为什么还能拿 0.5 分？

一条评测记录只有两个字段。把 `timeout` 从 `False` 改成 `True`，另一个字段原封不动，程序的成绩竟然从 0 涨到了 0.5。两次运行之间，唯一的“进步”是后一次超时了。

这道题来自 OpenEvolve。它让模型改写程序，调用评测器给候选程序打分，然后把选中的程序及其成绩交还给调用者。11 月 28 日，上游合并了我提交的修复。把这条记录从头算一遍，就能看清半分从哪里来。[OpenEvolve PR #625](https://github.com/algorithmicsuperintelligence/openevolve/pull/625)

## 半分出现在最后一步

用例里的程序返回了 `{"error": 0.0, "timeout": True}`。它没有提供综合分 `combined_score`。旧版 `run_evolution` 在整理结果时会取出所有整数和浮点数，求平均，写进返回值的 `best_score`。在 Python 里，`bool` 是 `int` 的子类。于是这两个值都通过了类型检查。

取平均时，`True` 按 1 参与运算。两项相加再除以二，正好是 0.5。只看这张成绩单，读者很容易脑补一句“程序完成了一半”。打开原始记录后才会发现，这半分全部来自记录超时的那个字段。即使给最终分数多保留几位小数，也解释不了它代表哪一部分工作。[合并前后的 API 代码](https://github.com/algorithmicsuperintelligence/openevolve/pull/625/files)

![同一条超时记录经过旧版和修复后的 API 汇总，分别得到 0.5 和 0.0](score-path.png)

## 把测试放到调用者取分的地方

项目原来就有统一计分函数 `get_fitness_score`，它在本例的回退路径里会排除布尔值。补丁让 API 收尾时也调用这个函数。现在原始记录仍然保留超时状态，汇总只取剩下的 0.0。这里演示的是这条记录的返回值。不同评测器可以明确定义自己的超时计分规则。[合并版本的计分函数](https://github.com/algorithmicsuperintelligence/openevolve/blob/abcc881d49543ccd7cdfdc669429d26ddac5e1c7/openevolve/utils/metrics_utils.py#L87-L152)

最好的一条回归测试短得几乎像道阅读题。测试让控制器直接交回一份固定的超时结果，随后通过用户会调用的 `run_evolution` 取出 `best_score`，断言它等于 0.0。即使底层函数单测全绿，只要有人在 API 出口重新写了一套有偏差的平均逻辑，这条断言就会报警。它也省去了故意等程序超时或调用模型的成本。[上游回归测试](https://github.com/algorithmicsuperintelligence/openevolve/blob/abcc881d49543ccd7cdfdc669429d26ddac5e1c7/tests/test_metric_integrity_guards.py#L259-L272)

## 给自己的评测器出两道题

第一道，只改一个状态字段，保持成绩字段不变，再从调用方读取最终分数。第二道，沿着同一条记录多走一步，读一遍系统给下一轮生成的反馈。OpenEvolve 的另一条测试固定了父子程序的数值成绩，只把超时从假改为真，要求反馈保留超时信息，并且不能把这个变化描述成“所有指标都改进了”。同一份数据要给人看，也要给模型看，这两处都值得验收。[反馈回归测试](https://github.com/algorithmicsuperintelligence/openevolve/blob/abcc881d49543ccd7cdfdc669429d26ddac5e1c7/tests/test_metric_integrity_guards.py#L18-L56)

我在 AgentDojo 的预印本里遇到了相反的考题。用户要求把活动写进 2024 年 4 月 25 日的日历，参考实现却写到了 2023 年的同一天。评分器只比较月日，于是漏掉了会改变任务结果的年份。社区贡献者 giselleevita 已提交修正参考日期的 PR，仍在审查。把这两个案例放在一起，检查评测器就有了一个具体起点。挑一个应当影响分数的字段，再挑一个只记录运行状态的字段，分别改一次，看调用者拿到什么。[AgentDojo 审计预印本](https://doi.org/10.5281/zenodo.23839673) · [原始问题](https://github.com/ethz-spylab/agentdojo/issues/244) · [社区修订](https://github.com/ethz-spylab/agentdojo/pull/247)
