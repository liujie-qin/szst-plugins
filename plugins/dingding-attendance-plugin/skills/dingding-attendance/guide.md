# 钉钉排班数据获取指南

> **用途**：供 AI 或开发者获取人员排班数据。
> - **中国员工排班**：通过钉钉开放平台 API 获取排班人员名单（不查打卡考勤、不查请假）。
> - **韩国员工考勤**：通过项目内部封装接口获取，数据存储在自有数据库，无需调用钉钉。

---

## ⚠️ 数据含义说明（重要）

本系统输出的"上班"/"休息"在中国员工和韩国员工中含义不同：

| | 中国员工（钉钉） | 韩国员工（内部接口） |
|--|-----------------|-------------------|
| 数据来源 | 钉钉排班表 | 自有数据库打卡 + 请假记录 |
| **"上班"含义** | **当天被安排了班次（计划）** | **实际有打卡记录（事实）** |
| **"休息"含义** | **当天没有被安排班次** | **没打卡且没请假，或有请假** |
| 能否反映实际出勤 | ❌ 不能，只反映排班计划 | ✅ 能 |

**中国员工的关键限制**：
- 只查询钉钉排班表（`listschedule`），**不查实际打卡记录、不查请假记录**
- "上班"仅表示排班表上安排了该员工当天上班，**不代表实际到岗**
- "休息"仅表示排班表上没有安排班次，**不代表实际未出勤**（可能是固定班制不走排班）
- 若需查实际出勤，需另行调用 `attendance/list` 等打卡接口（本系统未实现）

## 注意环境

时区 东八区

---

## 查询范围

查询钉钉全部考勤组的排班数据（不做考勤组过滤），仅排除 `group_id=-1`（无固定考勤组）的用户。

---

## 查询流程（排班人员名单，单天，不查打卡考勤）

```
1. 获取 access_token
        ↓
2. 调 listschedule，获取当日全员排班（无需 userIdList），记录 class_id 和 group_id
   → 排除 group_id=-1（无固定考勤组），保留所有其他考勤组
   → 无 class_id 的记录标记为"休息"（rest_uids），保留在结果中
        ↓
3. 逐部门拉取用户列表，建立 userId ↔ 姓名/部门/事业群 映射
   事业群 = 部门层级中 parentid == 1 的祖先部门（如 BSG贝色产业事业群、CMG中国医美产业事业群）
        ↓
4. 调 getsimplegroups，获取：
   - class_id → class_name 映射（班次名）
   - group_id → group_name 映射(考勤组名)
   - 各考勤组的 member_count（官方人数，用于对比）
        ↓
5. 按考勤组 → 班次分组输出 JSON（考勤组、班次、事业群、部门、姓名、userid、信息）
   终端汇总：每个考勤组"查到 N 人 / 钉钉后台 M 人"，不一致时 ⚠️ 提示
```

> **注意**：中国员工仅输出排班计划（是否被安排了班次），不反映实际打卡出勤。韩国员工输出的是实际出勤状态。

---

## 接口一：获取 access_token

**请求**

```
GET https://oapi.dingtalk.com/gettoken?appkey=xxx&appsecret=xxx
```

**参数说明**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `appkey` | string | 必填 | AppKey |
| `appsecret` | string | 必填 | AppSecret |

**钉钉接口需要AppKey/AppSecret，使用时询问获取，仅用于本次会话，不会被记录或保存**

**响应关键字段**

| 字段 | 说明 |
|------|------|
| `access_token` | 后续所有接口的凭证，有效期 7200 秒 |
| `errcode` | 0 表示成功，非 0 需检查 AppKey/AppSecret |

**注意事项**

- token 有效期 2 小时，单次脚本运行无需刷新
- 所有后续接口，`access_token` 必须放在 **URL query 参数**中，不能放请求体（否则报 `access_token is blank`）

---

## 接口二：全量排班查询（listschedule）

> 无需传 userIdList，直接返回全企业当日所有有排班的人。
> **此接口只返回排班计划，不返回实际打卡记录。**

**请求**

```
POST https://oapi.dingtalk.com/topapi/attendance/listschedule?access_token={TOKEN}
Content-Type: application/json

{
  "workDate": "2026-04-16",
  "offset": 0,
  "size": 200
}
```

**参数说明**

| 参数 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `workDate` | string | 格式 `YYYY-MM-DD` | 查询日期 |
| `offset` | int | 首次传 0 | 分页偏移 |
| `size` | int | 最大 200 | 每页数量 |

**响应关键字段**

```json
{
  "result": {
    "schedules": [
      {
        "userid": "user001",
        "check_type": "OnDuty",
        "plan_check_time": "2026-04-16 09:00:00",
        "class_id": 101,
        "group_id": 10
      }
    ],
    "has_more": true
  },
  "errcode": 0
}
```

**字段说明**

| 字段 | 说明 |
|------|------|
| `userid` | 用户 ID |
| `check_type` | `OnDuty`=上班，`OffDuty`=下班；每人每天通常返回两条记录。**⚠️ 极简记录中此字段缺失** |
| `plan_check_time` | 计划打卡时间，字符串格式 `"YYYY-MM-DD HH:MM:SS"`，截取 `[11:16]` 得 `HH:MM`。**⚠️ 极简记录中此字段缺失** |
| `class_id` | 班次 ID，用于匹配班次名。**⚠️ 极简记录和部分分页中缺失**，必须用 `.get()` 取值 |
| `group_id` | 考勤组 ID。极简记录中仍有此字段，可用于回退匹配考勤组名 |

**⚠️ 重要说明**

- `class_id` 是班次的真正标识符，**必须存入 scheduled**，用于后续通过 `getsimplegroups` 查班次名
- `group_id` 也必须存入，作为 `class_id` 缺失时的回退依据
- **极简记录缺陷**：部分排班制用户（尤其跨天班次如"技术晚班 16:00-次日00:00"）只返回 `{group_id, plan_id, userid}`，缺少 `check_type`/`plan_check_time`/`class_id`，同时 `attendance/list` 也查不到这些人的打卡数据（钉钉 API 缺陷，网页端显示正常）
- `group_id=-1` 表示无固定考勤组的用户，应排除
- 分页：`has_more=true` 时，`offset` 递增 200 继续请求

---

## 接口三：获取部门列表

**请求**

```
GET https://oapi.dingtalk.com/department/list?access_token={TOKEN}
```

**响应关键字段**

```json
{
  "department": [
    { "id": 123, "name": "技术部" },
    { "id": 456, "name": "运营部" }
  ]
}
```

**用途**：
- 拿到所有部门 `id`，用于下一步逐部门拉取用户
- 构建 `id → {name, parentid}` 映射，用于向上遍历找到**事业群**（`parentid == 1` 的祖先部门）


常见事业群：`BSG贝色产业事业群`、`CMG中国医美产业事业群`、`TEG技术工程事业群` 等。

---

## 接口四：按部门获取用户列表

**请求**

```
POST https://oapi.dingtalk.com/topapi/user/listsimple?access_token={TOKEN}
Content-Type: application/json

{
  "dept_id": 123,
  "cursor": 0,
  "size": 100
}
```

**参数说明**

| 参数 | 类型 | 说明 |
|------|------|------|
| `dept_id` | int | 部门 ID |
| `cursor` | int | 分页起始，首次传 0 |
| `size` | int | 每页数量，最大 100 |

**响应关键字段**

```json
{
  "result": {
    "list": [
      { "userid": "user001", "name": "张三" }
    ],
    "has_more": true
  }
}
```

**分页处理**：`has_more=true` 时，`cursor` 递增 100 继续请求，直到 `has_more=false`。

**建议**：同一 `userid` 可能出现在多个部门，以**第一次出现**的部门为准，后续去重。

---

## 接口五：获取考勤组班次配置（getsimplegroups）

> 用于获取所有考勤组的 `class_id → class_name` 映射，是获取班次名称的**推荐方式**。

**请求**

```
POST https://oapi.dingtalk.com/topapi/attendance/getsimplegroups?access_token={TOKEN}
Content-Type: application/json

{
  "offset": 0,
  "size": 10
}
```

**参数说明**

| 参数 | 类型 | 说明 |
|------|------|------|
| `offset` | int | 分页偏移，首次传 0 |
| `size` | int | 每页数量，最大 10 |

**响应关键字段**

```json
{
  "result": {
    "groups": [
      {
        "group_id": 123,
        "group_name": "BSG客服专用",
        "selected_class": [
          { "class_id": 101, "class_name": "客服上班" },
          { "class_id": 102, "class_name": "客服上午" },
          { "class_id": 103, "class_name": "客服下午" }
        ]
      }
    ],
    "has_more": true
  },
  "errcode": 0
}
```

**字段说明**

| 字段 | 说明 |
|------|------|
| `group_id` | 考勤组 ID |
| `group_name` | 考勤组名称 |
| `selected_class` | 该考勤组关联的班次列表 |
| `selected_class[].class_id` | 班次 ID，与 `listschedule` 返回的 `class_id` 对应 |
| `selected_class[].class_name` | 班次名称（如 `客服上班`、`总部时间`） |

**额外字段**

| 字段 | 说明 |
|------|------|
| `member_count` | 考勤组官方人数，用于与实际查询人数对比。**注意**：钉钉没有 API 能获取考勤组成员 userid 列表（已验证 `memberusers`/`listbygroup`/`minimumstaff/list`/`getusergroup`/`group/query` 均不返回成员列表），只能拿到人数 |

**分页处理**：`has_more=true` 时，`offset` 递增 10 继续请求。

**用法**：
1. 遍历所有考勤组，提取 `selected_class` 中的 `class_id → class_name`，建立映射表
2. 同时记录各考勤组的 `member_count`，用于终端汇总对比
3. 用 `listschedule` 返回的 `class_id` 匹配班次名

**休息判定**：`listschedule` 返回的记录中 `class_id` 缺失 = 当天没有被安排班次。这些人保留在结果中，班次列显示"休息"，状态为"休息"。不要用 `(on_time, off_time)` 时段作为分组 key，因为每人的 `plan_check_time` 有微差（如 08:30、08:32、08:44），会导致碎片化出几十甚至上百个"班次"。

**⚠️ `listschedule` 不返回完全无排班的人**：如果某人在钉钉后台的考勤组中，但整月排班表为空（如新入职未排班），`listschedule` 不会返回任何记录。这会导致实际查到人数少于 `member_count`，终端汇总会以 ⚠️ 提示差异。

> **⚠️ `getuserplandetail` 接口不可用**：`topapi/attendance/getuserplandetail` 实测 `planName` 字段始终返回空字符串，**已废弃，请使用 `getsimplegroups` 替代**。

---

## 数据结构建议

```python
# scheduled: uid -> {class_id, group_id}
# class_id 是班次的真正标识符，用于匹配班次名
# group_id 用于匹配考勤组名
scheduled = {
    "user001": {"class_id": 101, "group_id": 117040082},      # 有班次 → 排了班
    "user002": {"class_id": None, "group_id": 117040082},      # 无 class_id → 没排班
    "user003": {"class_id": None, "group_id": 1116055191},     # 极简记录 → 没排班
}

# rest_uids: 无 class_id 的用户集合 = 没排班
rest_uids = {uid for uid, s in scheduled.items() if not s.get('class_id')}

# class_name_map: class_id -> 班次名（来自 getsimplegroups）
class_name_map = {101: "客服上班", 102: "客服上午", 201: "总部时间"}

# group_name_map: group_id -> 考勤组名（来自 getsimplegroups）
group_name_map = {117040082: "BSG客服专用", 1116055191: "技术部值班"}

# group_member_count: group_name -> 官方人数（来自 getsimplegroups.member_count）
group_member_count = {"BSG客服专用": 69, "技术部值班": 8}

# user_bg: userid -> 事业群名（通过部门层级 parentid==1 向上遍历获取）
user_bg = {"user001": "BSG贝色产业事业群", "user002": "BSG贝色产业事业群"}

# 考勤组名获取：group_id → group_name_map
# 班次名获取：class_id 有值 → class_name_map；class_id 缺失 → "休息"
# 信息列：有 class_id → "上班"（排了班）；无 class_id → "休息"（没排班）
```

---

## 韩国员工考勤接口（内部封装）

> 韩国员工的考勤数据存储在自有数据库（非钉钉），通过项目内部接口获取，**无需调用钉钉 API**。
> **与中国员工不同，韩国接口返回的是实际打卡和请假记录，能反映真实出勤情况。**

### 接口说明

本系统对韩国员工考勤做了封装，数据来源：
- 打卡记录：`ding_task_assistant`（`type=1`，`date` 为 Unix 时间戳）
- 请假记录：`kr_leave_log`（`status=3` 为已审批，`start_time/end_time` 为时间戳，支持跨天请假）
- 人员分组：`dispatch_departments` + `dispatch_department_members`（`group_id=27` 为韩国组）

### 请求

```
GET https://chadm.beise.com/api.php?op=kr_attendance_by_date
         &date=2026-04-17
         &token=kr_attendance_2025
```

**请求头（必须）**

```
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `date` | string | ✅ | 查询日期，格式 `YYYY-MM-DD` |
| `token` | string | ✅ | 鉴权 token，固定值 `kr_attendance_2025` |

### 响应

```json
{
  "error_code": 0,
  "error_msg": "success",
  "data": [
    {
      "date":           "2026-04-17",
      "business_group": "AMG·KR爱美韩国产业事业群",
      "department":     "乘风科",
      "userid":         "user_kr_001",
      "name":           "丁乐悠",
      "check_in":       "10:00:00",
      "check_out":      "19:15:00",
      "status":         "上班",
      "leave_type":     ""
    },
    {
      "date":           "2026-04-17",
      "business_group": "AMG·KR爱美韩国产业事业群",
      "department":     "胜羽科",
      "userid":         "user_kr_002",
      "name":           "陈嘉敏",
      "check_in":       "",
      "check_out":      "",
      "status":         "请假",
      "leave_type":     "韩国年假"
    }
  ]
}
```

### 响应字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `date` | string | 查询日期 |
| `business_group` | string | 所属事业群名称（如 `AMG·KR爱美韩国产业事业群`） |
| `department` | string | 所属部门名称（如 `乘风科`、`胜羽科`、`闪电车队`） |
| `userid` | string | 钉钉 userid |
| `name` | string | 姓名 |
| `check_in` | string | 上班打卡时间（`HH:MM:SS`），未打卡为空字符串 |
| `check_out` | string | 下班打卡时间（`HH:MM:SS`），未打卡为空字符串 |
| `status` | string | 出勤状态（见下表） |
| `leave_type` | string | 请假类型；`status=上班` 时若同时有请假记录也会填充（如半天假） |

### status 枚举值

| 值 | 含义 |
|----|------|
| `上班` | 上下班均已打卡 |
| `缺卡` | 有打卡记录但上下班时间均为 0 |
| `缺上班卡` | 有下班打卡，但无上班打卡 |
| `缺下班卡` | 有上班打卡，但无下班打卡 |
| `请假` | 无打卡记录，但有已审批请假单覆盖当天 |
| `休息` | 无打卡记录，也无请假记录 |

### json 输出状态映射

韩国考勤 json 最终只输出 **上班** 和 **休息** 两种状态：

| 接口原始 status | 输出信息 | 说明 |
|----------------|---------|------|
| `上班`、`缺卡`、`缺上班卡`、`缺下班卡` | `上班` | 有打卡记录算上班 |
| `请假`、`休息` | `休息` | 请假（含韩国调休、年假等）归为休息 |

### 注意事项

- 结果按 `department → name` 排序
- 跨天请假（如年假跨多天）只要区间与查询日有交集即计入
- 同一人当天多条请假记录，`leave_type` 用 `/` 拼接（如 `年假/事假`）
- 以下 userid 已被过滤（离职/特殊账号）：`1061, 1062, 1063, 1114, 1231`

---

## 常见错误

### 钉钉开放平台接口

| 错误信息 | 原因 | 解决 |
|---------|------|------|
| `access_token is blank` | token 放在了请求体而非 URL | 改为 URL query 参数 |
| `errcode: 60011` | 无权限访问该部门 | 检查应用权限范围 |
| `errcode: 40014` | token 已过期 | 重新获取 token |
| `listschedule` 返回极简记录（仅 group_id/plan_id/userid） | 排班制跨天班次的 API 缺陷 | 无 `class_id` 一律标记为"休息"，保留在 JSON 中 |
| `listschedule` 部分记录缺少 `class_id` | 当天没排班或 API 数据不完整 | 用 `.get()` 安全取值，标记为"休息" |
| 实际人数少于 `member_count` | 有人在考勤组但整月无排班（如新入职未排班） | `listschedule` 不返回完全无排班的人，终端汇总 ⚠️ 提示差异；无 API 获取考勤组成员列表 |
| `getuserplandetail` 返回 `planName` 为空 | **该接口已废弃不可用** | 改用 `getsimplegroups` 获取班次名称 |
| `getsimplegroups` 无 `selected_class` | 考勤组无班次配置 | 跳过该组，不影响其他组 |

### 韩国员工考勤接口

| error_code | 原因 | 解决 |
|-----------|------|------|
| `403` | token 不正确 | 检查 token 是否为 `kr_attendance_2025` |
| `400` | date 参数缺失或格式错误 | 传入格式 `YYYY-MM-DD` 的字符串 |
| `0`，data 为空数组 | group_id=27 下无成员，或成员全被过滤 | 检查韩国组配置 |


---

## 最终输出（JSON）

中国排班 + 韩国考勤合并为一个 JSON 文件，输出路径：`~/Desktop/attendance_{YYYY-MM-DD}.json`（代码中用 `os.path.expanduser("~/Desktop/")` 拼接）

### 输出结构

```json
{
  "date": "2026-04-16",
  "total": 665,
  "data": [
    {
      "考勤组": "BSG客服专用",
      "班次": "客服上班",
      "事业群": "BSG贝色产业事业群",
      "部门": "客户服务一部",
      "姓名": "张三",
      "userid": "user001",
      "信息": "上班"
    },
    {
      "考勤组": "韩国考勤",
      "班次": "韩国考勤",
      "事业群": "AMG·KR爱美韩国产业事业群",
      "部门": "乘风科",
      "姓名": "丁乐悠",
      "userid": "user001",
      "信息": "上班"
    }
  ]
}
```

### 字段说明

| 字段 | 中国排班来源 | 韩国考勤来源 | 说明 |
|------|-------------|-------------|------|
| `考勤组` | `group_name_map`（通过 `group_id` 匹配） | 固定值 `韩国考勤` | 考勤组名称 |
| `班次` | `class_name_map`（通过 `class_id` 匹配） | 固定值 `韩国考勤` | 中国：班次名称（无 class_id 时"休息"）；韩国：固定值 |
| `事业群` | 部门层级（`parentid==1` 的祖先部门） | `business_group` 字段 | 事业群名称 |
| `部门` | 接口四用户列表 | `department` 字段 | 用户所属部门 |
| `姓名` | 接口四用户列表 | `name` 字段 | 用户姓名 |
| `userid` | `listschedule` 返回的钉钉 userid | `userid` 字段（钉钉 userid） | 钉钉 userid |
| `信息` | 有 `class_id` → `上班`（排了班），无 → `休息`（没排班） | 状态映射（见上方韩国状态映射规则） | 只有 `上班` 或 `休息` 两种值 |

### 韩国状态映射规则

见上方「韩国员工考勤接口 → json 输出状态映射」。

### 排序规则

考勤组 → 信息（休息→上班 升序）→ 班次 → 事业群 → 部门

### 终端汇总

每个考勤组显示"查到 N 人 / 钉钉后台 M 人"，不一致时加 `⚠️ 差 X 人未排班` 提示。
