# Python 测开高频面试题沉淀

## Day 01：数据结构与深浅拷贝
1. **Q：list、tuple、set、dict 的核心区别与测试场景应用？**
   - 思路：从可变性、有序性、元素唯一性、查找时间复杂度（list/tuple 查找 $O(n)$，dict/set 基于哈希表查找 $O(1)$）四个维度讲，再落到测试场景（set 做字段缺失校验/数据去重、tuple 存状态白名单、dict 存接口响应）。
2. **Q：浅拷贝（`copy.copy` / `dict.copy()`）和深拷贝（`copy.deepcopy`）的区别？测试开发中什么时候会踩坑？**
   - 思路：浅拷贝只复制最外层容器，内层嵌套的 list/dict 仍指向同一内存地址；在接口测试中复用公共请求体模板（JSON 嵌套结构）构造多条用例数据时，用浅拷贝会导致用例之间数据污染，必须用 `deepcopy`。
3. **Q：为什么 `d.get("data", {}).get("id")` 在接口返回 `{"data": None}` 时依然会报错？怎么解决？**
   - 思路：`dict.get(key, default)` 只有在 `key` 不存在时才返回 `default`，当 `key` 存在但值为 `None` 时返回的是 `None`。应写作 `(d.get("data") or {}).get("id")`。
