# SZST 插件市场

内部工具插件市场，包含钉钉排班考勤等业务技能。

---

## 包含插件

### dingding-attendance-plugin — 钉钉排班与考勤数据获取

覆盖两类考勤数据：

- **中国员工**：通过钉钉开放平台 API（`listschedule`）获取排班计划，反映"是否被安排了班次"
- **韩国员工**：通过内部封装接口获取实际打卡与请假记录，反映真实出勤情况

最终合并输出 JSON 文件到 `~/Desktop/attendance_{YYYY-MM-DD}.json`。

---

## 安装方法

1. 将本仓库推送到 GitHub（例如 `your-org/szst-plugins`）

2. 在 Cowork 或 Claude Code 中运行：

```
/plugin marketplace add your-org/szst-plugins
/plugin install dingding-attendance-plugin@szst-plugins
```

3. 安装后直接使用技能：

```
/dingding-attendance-plugin:dingding-attendance
```

---

## 触发词

排班、考勤、上班、休息、打卡、今天谁上班、谁在上班、出勤、班次、考勤组、钉钉人员、韩国打卡、请假

---

## 注意事项

- 查询中国员工排班需要提供钉钉 AppKey / AppSecret（仅用于本次会话，不会被保存）
- 韩国员工考勤无需额外凭证，token 已内置
- 时区：东八区（UTC+8）
