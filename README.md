# LeetCodeLib

A library for solving LeetCode problems in Elixir.

这是作者使用 Elixir 编程语言解决一些 LeetCode 算法题的代码库.

众所周知, Elixir 是一门**函数式、动态类型、运行在 Erlang 虚拟机**上的编程语言, 其语法和特性与其他主流编程语言有很大不同. 这使得很多算法题的解法在 Elixir 中有着独特的实现方式.

需要注意的是, 如下解决方法均保证可以通过 LeetCode 的所有测试用例, 但不一定是最优解法, 也不一定是最优雅的解法. 这些解法仅供参考, 以帮助读者理解 Elixir 的语法习惯和特性.

## Include

目前包含的题目有: (按解决时间排序)

- [1. Two Sum](https://leetcode.com/problems/two-sum/), 1 Solution
- [62. Unique Paths](https://leetcode.com/problems/unique-paths/), 1 Solution
- [60. Permutation Sequence](https://leetcode.com/problems/permutation-sequence/), 1 Solution
- [68. Text Justification](https://leetcode.com/problems/text-justification/), 1 Solution
- [69. Sqrt(x)](https://leetcode.com/problems/sqrtx/), 1 Solution
- [77. Combinations](https://leetcode.com/problems/combinations/), 3 Solutions
- [78. Subsets](https://leetcode.com/problems/subsets/), 1 Solution
- [97. Interleaving String](https://leetcode.com/problems/interleaving-string/), 2 Solutions
- [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/), 1 Solution
- [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/), 1 Solution
- [123. Best Time to Buy and Sell Stock III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/), 2 Solutions
- [126. Word Ladder II](https://leetcode.com/problems/word-ladder-ii/), 1 Solution
- [128. Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/), 2 Solutions
- [134. Gas Station](https://leetcode.com/problems/gas-station/), 1 Solution
- [139. Word Break](https://leetcode.com/problems/word-break/), 1 Solution
- [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/), 1 Solution

以下来自 LeetCode 的每日题目:
- [3983. Subsequence after One Replacement](https://leetcode.com/problems/subsequence-after-one-replacement/), 1 Solution
- [3732. Maximum Product of Two Elements in an Array](https://leetcode.com/problems/maximum-product-of-two-elements-in-an-array/), 1 Solution
- [1844. Replace All Digits with Characters](https://leetcode.com/problems/replace-all-digits-with-characters/), 1 Solution
- [2295. Replace Elements in an Array](https://leetcode.com/problems/replace-elements-in-an-array/), 1 Solution
- [2088. Count Fertile Pyramids in a Land](https://leetcode.com/problems/count-fertile-pyramids-in-a-land/), 1 Solution

## Installation (Not published yet)

If [available in Hex](https://hex.pm/docs/publish), the package can be installed
by adding `leetcodes` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:leetcodes, "~> 0.1.0"}
  ]
end
```

Documentation can be generated with [ExDoc](https://github.com/elixir-lang/ex_doc)
and published on [HexDocs](https://hexdocs.pm). Once published, the docs can
be found at <https://hexdocs.pm/leetcodes>.

