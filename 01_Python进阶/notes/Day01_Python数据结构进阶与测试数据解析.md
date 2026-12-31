# Day 01：Python 核心数据结构进阶与测试数据解析

## 一、今日学习目标
1. 熟练运用 **字典（dict）、列表（list）、集合（set）、元组（tuple）** 处理接口返回的嵌套 JSON 数据。
2. 掌握 `dict.get()` 安全取值、集合差集/交集比对字段、字典浅拷贝与深拷贝避坑。
3. 初始化个人独立的 Windows Python 虚拟环境（`.venv`），养成零硬编码、可迁移的工程习惯。

---

## 二、核心知识点速记

### 1. 为什么测试开发每天都在写 dict / list / set / tuple？
接口返回的 JSON 解析到 Python 里，本质上就是 **dict 套 list，list 套 dict**。
- **dict（字典）**：存单条接口响应、请求头、用户信息（键值对，查找复杂度 $O(1)$）。
  - 避坑：线上接口经常少返回字段，直接用 `resp["data"]["token"]` 会触发 `KeyError` 导致脚本直接崩掉；改用链式 `.get()` 安全取值：`(resp.get("data") or {}).get("token")`。
- **list（列表）**：存订单列表、商品列表、批量测试数据（有序、可重复）。
  - 避坑：遍历列表时**不要直接修改原列表**；复制嵌套字典/列表时用 `copy.deepcopy()`，避免“改了一条用例的数据，把全局模板也污染了”。
- **set（集合）**：天然去重 + 集合运算（交集 `&`、并集 `|`、差集 `-`）。
  - 测试神技：**校验接口返回的字段集合是否齐全**，用 `expected_keys - actual_keys` 一行找出缺失字段，比写一堆 `if "id" in data` 干净十倍。
- **tuple（元组）**：不可变序列，适合存放**不允许被测试代码意外修改的常量**（如合法的订单状态集合、不可变的 HTTP 成功状态码 `(200, 201)`）。

### 2. 常见错误清单
1. `resp.get("data", {}).get("user")` 的隐藏坑：如果接口返回 `{"data": None}`，`resp.get("data", {})` 返回的是 `None` 而不是 `{}`，紧接着 `.get("user")` 会报 `AttributeError`。正确写法：`(resp.get("data") or {}).get("user")`。
2. 多条用例共用同一个请求体模板字典时，直接 `payload = BASE_PAYLOAD` 修改字段，导致后面的用例串数据。正确写法：`copy.deepcopy(BASE_PAYLOAD)`。

---

## 三、最小可运行示例

```python
import copy

# 模拟订单查询接口返回的 JSON 数据（已转为 Python dict）
api_response = {
    "code": 0,
    "msg": "success",
    "data": {
        "user_id": 10086,
        "orders": [
            {"order_id": "ORD001", "amount": 99.5, "status": "PAID"},
            {"order_id": "ORD002", "amount": 0.0, "status": "CANCELLED"},
            {"order_id": "ORD001", "amount": 99.5, "status": "PAID"},  # 模拟接口异常返回的重复订单
        ],
    },
}

# 1. 安全取值：防止 data 为 None 或缺失导致脚本崩溃
data = api_response.get("data") or {}
orders = data.get("orders") or []

# 2. 用 tuple 定义不可变的合法状态白名单
VALID_STATUSES = ("PAID", "PENDING", "CANCELLED")

# 3. 用 set 检查必需字段是否缺失 & 订单号是否重复
required_fields = {"order_id", "amount", "status"}
seen_order_ids = set()

for idx, order in enumerate(orders, start=1):
    missing_fields = required_fields - set(order.keys())
    if missing_fields:
        print(f"[FAIL] 第 {idx} 条订单缺失字段: {missing_fields}")

    oid = order.get("order_id")
    if oid in seen_order_ids:
        print(f"[WARN] 发现重复订单号: {oid}")
    else:
        seen_order_ids.add(oid)

    status = order.get("status")
    if status not in VALID_STATUSES:
        print(f"[FAIL] 订单 {oid} 状态非法: {status}")

# 4. 深拷贝避免污染公共测试数据模板
base_payload = {"user": {"id": 1, "role": "tester"}, "tags": ["smoke"]}
case_payload = copy.deepcopy(base_payload)
case_payload["tags"].append("regression")

print("唯一订单数:", len(seen_order_ids))
print("原始模板 tags（未被污染）:", base_payload["tags"])
print("用例数据 tags:", case_payload["tags"])
```

---

## 四、代码点评与复盘记录（提交练习后补充）
- 待练习提交后更新。
