# API 文档

## 1. 查询订阅信息

### 接口地址
`POST /tool/subscription_status`

### 请求参数
| 参数名   | 类型   | 是否必填 | 描述         |
|----------|--------|----------|--------------|
| tool_id  | number | 是       | 工具的唯一标识 |

### 响应示例
```json
{
  "code": 1,
  "data": {
    "end_time": 1743241027923,
    "plan_level": 4,
    "plan_level_text": "铂金"
  },
  "message": "获取成功"
}
```

## 2. 查询订阅信息

### 接口地址
`POST /tool/subscription_status`

### 请求参数
| 参数名   | 类型   | 是否必填 | 描述         |
|----------|--------|----------|--------------|
| tool_id  | number | 是       | 工具的唯一标识 |

### 响应示例
```json
{
  "code": 1,
  "data": null,
  "message": "成功打开"
}
```