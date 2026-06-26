# 东方财富证券交易 API

单文件 Python 客户端，对接东方财富证券交易网关 `jywg.18.cn`，支持完整的查询与交易功能。

## 安装

```bash
pip install requests pycryptodome ddddocr pillow
```

`eastmoney_trade_api.py` 无其他依赖，直接复制到项目中即可使用。

## 快速开始

```python
from eastmoney_trade_api import EastMoneyTradeAPI

api = EastMoneyTradeAPI()
api.login(account_no="540630xxxxxx", password="your_trade_password")

# 查询
balance = api.get_balance()
positions = api.get_positions()

# 交易
api.buy("000001", price=12.50, amount=100)    # 买入 100 股
api.sell("000001", price=13.00, amount=100)    # 卖出 100 股
api.cancel_entrust("25405")                    # 撤单

api.logout()
```

## API 参考

### 登录与会话

| 方法 | 参数 | 返回 | 说明 |
|------|------|------|------|
| `login(account_no, password)` | 资金账号, 交易密码 | `{"success": True}` | RSA 加密 + OCR 验证码自动登录 |
| `logout()` | — | — | 退出并清除本地会话缓存 |

登录流程：识别验证码 → RSA 加密密码 → POST 到 `jywg.18.cn` → 获取 `validate_key` → 本地 pickle 缓存。二次调用直接从缓存恢复，无需重新输入密码。

### 账户查询

| 方法 | 返回 | 说明 |
|------|------|------|
| `get_balance()` | `dict` | 总资产、可用资金、冻结资金、持仓市值 |
| `get_positions()` | `list[dict]` | 持仓列表，含当日盈亏（`daily_pl`/`daily_pl_pct`） |

**get_balance() 返回结构：**
```python
{
    "asset_balance": 14775.44,    # 总资产
    "current_balance": 10.30,     # 当前余额
    "enable_balance": 543.34,     # 可用资金
    "frozen_balance": 0.0,        # 冻结资金
    "market_value": 14232.0,      # 持仓市值
}
```

**get_positions() 返回结构：**
```python
[{
    "stock_code": "002176",       # 证券代码
    "stock_name": "江特电机",      # 证券名称
    "current_amount": 300,        # 持仓数量
    "enable_amount": 300,         # 可用数量
    "cost_price": 11.127,         # 成本价
    "last_price": 10.91,          # 最新价
    "market_value": 3273.0,       # 市值
    "income_balance": -65.0,      # 累计盈亏
    "daily_pl": -65.0,            # 当日盈亏
    "daily_pl_pct": -1.9473,      # 当日盈亏百分比
}]
```

### 当日委托 / 成交

| 方法 | 返回 | 说明 |
|------|------|------|
| `get_today_entrusts()` | `list[dict]` | 当日委托列表 |
| `get_today_deals()` | `list[dict]` | 当日成交列表 |

### 交易

| 方法 | 参数 | 说明 |
|------|------|------|
| `buy(stock_code, price, amount)` | 股票代码, 价格, 数量(股) | 提交买入委托 |
| `sell(stock_code, price, amount)` | 股票代码, 价格, 数量(股) | 提交卖出委托 |
| `cancel_entrust(entrust_no)` | 委托编号 | 撤销委托 |

撤单逻辑：自动从当日委托查找该委托的完整信息（推断市场 HA/SA、买卖方向 mmlb），发送 `Trade/cancelStockWEB` 请求，遇到网络繁忙自动重试 3 次。

### 历史查询

| 方法 | 参数 | 日期格式 | 说明 |
|------|------|---------|------|
| `get_his_entrusts(start, end)` | 开始日期, 结束日期 | `YYYYMMDD` | 历史委托 |
| `get_his_deals(start, end)` | 开始日期, 结束日期 | `YYYYMMDD` | 历史成交 |
| `get_funds_flow(start, end)` | 开始日期, 结束日期 | `YYYY-MM-DD` | 交割单（资金流水） |

**get_his_entrusts() 返回结构：**
```python
[{
    "entrust_no": "241455",
    "stock_code": "600392",
    "stock_name": "盛和资源",
    "bs_type": "B",
    "bs_name": "证券买入",
    "entrust_price": 28.77,
    "entrust_amount": 100,
    "deal_price": 28.77,          # 成交价（未成交为 0）
    "deal_amount": 100,           # 成交量（未成交为 0）
    "entrust_status": "已成",
    "report_time": "2026-06-17 09:33:19",
    "market": "沪市A股",
    "remark": "",
}]
```

**get_his_deals() 返回结构：**
```python
[{
    "bizdate": "20260616",
    "match_time": "2026-06-16 13:44:28",
    "stock_code": "600584",
    "stock_name": "长电科技",
    "bs_name": "证券买入",
    "match_price": 76.45,
    "match_qty": 100,
    "match_amt": 7645.0,
    "fee_sxf": 5.0,               # 手续费
    "fee_yhs": 0.0,               # 印花税
    "fee_ghf": 0.08,              # 过户费
    "fee_jsxf": 4.59,             # 经手费
    "fee_total": 9.67,            # 费用合计
    "fund_effect": -7650.08,      # 发生金额（负=支出）
    "stk_balance": 100,           # 股份余额
    "fund_balance": 1095.07,      # 资金余额
}]
```

**get_funds_flow() 返回结构：**
```python
[{
    "bizdate": "20260617",
    "biz_time": "2026-06-17 09:33:19",
    "stock_code": "600392",
    "stock_name": "盛和资源",
    "biz_name": "证券买入",        # 业务类型（含银证转账）
    "match_price": 28.77,
    "match_qty": 100,
    "match_amt": 2877.0,
    "fee_total": 9.87,
    "fund_effect": -2882.03,      # 发生金额
    "fund_balance": 0.10,         # 资金余额
    "stk_balance": 200,           # 股份余额
}]
```

## Session 缓存

登录成功后，会话自动序列化到本地文件（默认 `eastmoney_trader.session`）。下次创建 API 实例时自动恢复，无需重新识别验证码。

```python
# 自定义缓存文件路径
api = EastMoneyTradeAPI(session_file="admin.session")

# 多账户场景：每个账户独立缓存
api_a = EastMoneyTradeAPI(session_file="account_a.session")
api_b = EastMoneyTradeAPI(session_file="account_b.session")
```

## 错误处理

```python
try:
    api.buy("000001", price=12.5, amount=100)
except Exception as e:
    print(f"交易失败: {e}")
```

- 登录失败（密码错误/账号错误）：立即抛出异常
- 网络繁忙/系统繁忙：自动重试最多 5 次（登录）或 3 次（撤单）
- `None` 值字段自动转为 `0`，不会抛出 `TypeError`

## 安全说明

- 交易密码不会明文存储到磁盘，仅在内存中用于登录
- Session 缓存文件包含 Cookie 和鉴权 Token，建议设置合适的文件权限
- RSA 公钥用于密码加密传输，与东方财富官方网页版一致

## 依赖项

| 包 | 用途 |
|----|------|
| `requests` | HTTP 请求 |
| `pycryptodome` | RSA 密码加密 |
| `ddddocr` | 验证码 OCR 识别 |
| `pillow` | OCR 图片处理 |
