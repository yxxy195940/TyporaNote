# LeetCode 75 与 Java 自定义排序练习

[LeetCode 75 学习计划](https://leetcode.cn/studyplan/leetcode-75/) 是力扣精选的 75 道面试题，适合在三个月内备考。可以按专题选做，完整目录见[官方题单](https://leetcode.com/studyplan/leetcode-75/)。单独写作 [LC75 颜色分类](https://leetcode.cn/problems/sort-colors/description/) 时，指的是一道要求原地排序的题。

**先练排序**。今天做学生成绩练习和 LC2545，下一次做 HJ68 和 LC1636。能解释“同分时怎么办”之后，再进入 LeetCode 75 的区间题。

## 1. 热身：同一份成绩表，三种排序规则

每行依次是学号、年龄、成绩。每次练习都从原始顺序开始，先写出预期学号顺序，再运行代码核对。

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[][] students = {
            {1, 20, 90}, {2, 18, 85}, {3, 19, 90},
            {4, 21, 95}, {5, 18, 90}, {6, 18, 90}
        };

        // 在这里写 Arrays.sort(students, ...);

        for (int[] row : students) {
            System.out.print(row[0] + " ");
        }
    }
}
```

| 练习 | 排序规则 | 预期学号顺序 |
| --- | --- | --- |
| A | 成绩降序，同分保留输入顺序 | 4 1 3 5 6 2 |
| B | 成绩降序，同分按年龄升序，两项都相同保留输入顺序 | 4 5 6 3 1 2 |
| C | 在 B 的基础上，成绩和年龄都相同时按学号降序 | 4 6 5 3 1 2 |

观察 5 号和 6 号。B 中两人比较结果为 0，稳定排序会保留输入顺序。C 中学号参与比较，6 号排在 5 号前面。原题 HJ68 要求的是 A 的同分处理方式。

**Java 提示**

- 对 `int[][]` 排序时，比较器收到的 `a` 和 `b` 各是一整行 `int[]`。对单个 `int[]` 不能直接传入比较器。
- 对第 `k` 列升序用 `Integer.compare(a[k], b[k])`，降序交换参数。避免用减法比较，尤其是区间端点可能接近整数上下界时。
- 主字段比较结果非零就直接返回，等于零才比较下一项。也可以用 `Comparator.comparingInt(...).thenComparingInt(...)`。若只想反转主字段，就在追加次字段之前调用 `reversed()`。
- 使用 `Arrays.sort` 排序对象数组可以保留相等元素的输入顺序。沿用 HJ3 的 `TreeSet` 时要小心，比较器若只比较成绩，集合会把同分学生视为重复元素。

## 2. 计划外的排序专项

按顺序练习。每次提交前先构造一个能检验排序规则的例子。

- [ ] [LC2545 根据第 K 场考试的分数排序](https://leetcode.cn/problems/sort-the-students-by-their-kth-score/) · 把热身 A 的固定列换成参数 `k`。原题分数互不相同，重点是整行移动。
- [ ] [HJ68 成绩排序](https://www.nowcoder.com/practice/8e400fd9905747e4acc2aeed7240978b) · 使用 `List<Student>` 接收输入，按要求升序或降序。测试三人同分、姓名与输入顺序不一致的情况。
- [ ] [LC1636 按照频率将数组升序排序](https://leetcode.cn/problems/sort-array-by-increasing-frequency/) · 先统计频率，再按频率升序、数值降序排列。用 `[4,4,2,2,3]` 检查能否得到 `[3,4,4,2,2]`。
- [ ] [LC1337 矩阵中战斗力最弱的 K 行](https://leetcode.cn/problems/the-k-weakest-rows-in-a-matrix/) · 建立“士兵数、原行号”记录，先比较士兵数，再比较原行号，两项都按升序。
- [ ] [LC937 重新排列日志文件](https://leetcode.cn/problems/reorder-data-in-log-files/description/) · 字母日志优先，按内容再按标识符排序。数字日志保持相对顺序。

## 3. LeetCode 75 内的排序应用

以下四题都在官方计划内。前两题练二维数组排序，后两题需要优先队列，可以晚些做。

- [ ] [LC435 无重叠区间](https://leetcode.cn/problems/non-overlapping-intervals/) · 尝试按右端点升序排列，再贪心保留区间。相邻区间可以共用一个端点。
- [ ] [LC452 用最少数量的箭引爆气球](https://leetcode.cn/problems/minimum-number-of-arrows-to-burst-balloons/description/) · 同样按右端点排序，判断下一只气球是否还能被上一箭射中。
- [ ] [LC2462 雇佣 K 位工人的总代价](https://leetcode.cn/problems/total-cost-to-hire-k-workers/) · 在当前候选人中，先比费用再比下标。每次选择后要更新候选范围。
- [ ] [LC2542 最大子序列的分数](https://leetcode.cn/problems/maximum-subsequence-score/description/) · 把同一下标的两个数配成一行，按第二个数降序扫描，用小根堆维护第一列的候选值。

**区间自测**：输入 `[[1,2],[2,3]]`，LC435 要删除 0 个区间，LC452 只需 1 支箭。两题都可以先按右端点排序，区别在于端点相等时，前者允许同时保留，后者允许同一箭命中两个气球。

## 4. 原来 19 道题与 LeetCode 75 的对应关系

原清单有 11 道牛客题和 8 道力扣题。力扣原题直接重合的是 **LC11**。牛客 **HJ52** 与 **LC72** 的核心问题相同，可以用同一套状态转移练习两种输入方式。其余配对仅代表技能相关，表中的“保留原题”表示 75 题里缺少直接对应的专项。

| 原题 | LeetCode 75 中的相关练习 | 练习重点 |
| --- | --- | --- |
| [HJ3 明明的随机数](https://www.nowcoder.com/practice/3245215fffb84b7b81285493eae92ff0) | [LC2215 找出两数组的不同](https://leetcode.cn/problems/find-the-difference-of-two-arrays/) | 去重、集合差集。HJ3 另要求升序 |
| [HJ17 坐标移动](https://www.nowcoder.com/practice/119bcca3befb405fbe58abe9c532eb29) | [LC151 反转字符串中的单词](https://leetcode.cn/problems/reverse-words-in-a-string/) | 切分与过滤，合法指令判断单独练 |
| [HJ18 IP 地址与掩码](https://www.nowcoder.com/practice/de538edd6f7e4bc3a5689723a7435682) | 保留原题 | 输入校验、掩码合法性、分类统计 |
| [HJ29 字符串加解密](https://www.nowcoder.com/practice/2aa32b378a024755a3f251e75cbf233a) | [LC1768 交替合并字符串](https://leetcode.cn/problems/merge-strings-alternately/) | 逐字符处理、构造结果，字符映射另练 |
| [HJ30 字符串合并处理](https://www.nowcoder.com/practice/d3d8e23870584782b3dd48f26cb39c8f) | 保留原题 | 奇偶下标分组排序与十六进制转换 |
| [HJ64 MP3 光标位置](https://www.nowcoder.com/practice/eaf5b886bd6645dd9cfb5406f3753e15) | [LC643 子数组最大平均数 I](https://leetcode.cn/problems/maximum-average-subarray-i/) | HJ64 模拟光标与显示范围，LC643 练定长滑窗 |
| [HJ68 成绩排序](https://www.nowcoder.com/practice/8e400fd9905747e4acc2aeed7240978b) | LC435、LC452，见第 3 节 | 从按成绩排序过渡到按区间端点排序 |
| [HJ61 放苹果](https://www.nowcoder.com/practice/bfd8234bb5e84be0b493656e390bdebf) | [LC62 不同路径](https://leetcode.cn/problems/unique-paths/) | 二维计数 DP，分别思考分类依据 |
| [HJ67 24 点游戏算法](https://www.nowcoder.com/practice/fbc417f314f745b1978fc751a54ac8cb) | [LC216 组合总和 III](https://leetcode.cn/problems/combination-sum-iii/) | 递归选择、回溯、终止条件 |
| [HJ24 合唱队](https://www.nowcoder.com/practice/6d9d69e3898f45169a441632b325c7b4) | [LC334 递增的三元子序列](https://leetcode.cn/problems/increasing-triplet-subsequence/) | 从判断递增关系过渡到双向最长递增子序列 |
| [HJ52 计算字符串的编辑距离](https://www.nowcoder.com/practice/3959837097c7413a961a135d7104c314) | [LC72 编辑距离](https://leetcode.cn/problems/edit-distance/) | 同一核心问题，插入、删除、替换 |
| [LC11 盛最多水的容器](https://leetcode.cn/problems/container-with-most-water/) | **原题收录** | 相向双指针，解释为什么可以移动短边 |
| [LC42 接雨水](https://leetcode.cn/problems/trapping-rain-water/) | LC11 盛最多水的容器 | 相向双指针，区分最大面积与逐列积水量 |
| [LC3 无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | [LC1004 最大连续 1 的个数 III](https://leetcode.cn/problems/max-consecutive-ones-iii/) | 可变长度窗口，明确何时收缩左边界 |
| [LC200 岛屿数量](https://leetcode.cn/problems/number-of-islands/) | [LC547 省份数量](https://leetcode.cn/problems/number-of-provinces/) / [LC994 腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/) | 前者练连通分量，后者练网格多源 BFS |
| [LC96 不同的二叉搜索树](https://leetcode.cn/problems/unique-binary-search-trees/) | 保留原题 | 枚举根节点，左右子树方案数相乘后累加 |
| [LC122 买卖股票的最佳时机 II](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-ii/) | [LC714 买卖股票的最佳时机含手续费](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | 在持有、空仓两种状态上加入手续费 |
| [LC123 买卖股票的最佳时机 III](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-iii/) | LC714 买卖股票的最佳时机含手续费 | 复用持有与空仓的状态定义，原题还限制交易次数 |
| [LC213 打家劫舍 II](https://leetcode.cn/problems/house-robber-ii/) | [LC198 打家劫舍](https://leetcode.cn/problems/house-robber/) | 先做线性版本，再处理首尾相邻的约束 |
