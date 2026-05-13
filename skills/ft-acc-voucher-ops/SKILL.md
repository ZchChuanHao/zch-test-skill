---
name: ft-acc-voucher-ops
description: Diagnose ft-acc-engine voucher posting, voucher conversion, and accounting-send failures. Use when the user reports 记账失败, 制证失败, 凭证发送失败, SAP/NC入账失败, or provides reimbursement bill numbers such as NJD/BZD and asks Codex to locate the cause and suggest handling steps. This skill is read-only and should query evidence before giving an operations conclusion.
---

# FT Acc Voucher Ops

## Purpose

Use this skill as the operational runbook for voucher/accounting failures in `ft-acc-engine`.

Keep this skill focused on diagnosis and handling advice. Use the `ft-acc-db-inspector` skill or its read-only query helper for database access, and never execute write SQL from this skill.

## Safety Rules

- Only run read-only SQL: `select`, `show`, `desc`, `describe`, `explain`, `with`.
- Do not repair production data directly. Generate proposed SQL or handling advice only after explaining the evidence.
- Do not expose passwords or full JDBC URLs.
- If row-level data may be sensitive, retrieve only the involved bill numbers first and summarize the relevant fields.

## Workflow

### 1. Identify the Input Type

- Treat numbers starting with `NJD` or `BZD` as reimbursement bill numbers and query by `acc_voucher_log.reimb_bill_code`.
- If the user provides a voucher id, voucher number, task id, or unclear identifier, inspect table columns first and choose the narrowest lookup.
- When multiple bill numbers are provided, query them in one `in (...)` statement and diagnose each bill separately.

### 2. Query Voucher Logs

For reimbursement bill numbers:

```sql
select *
from acc_voucher_log
where reimb_bill_code in ('<bill_no_1>', '<bill_no_2>')
  and is_deleted = '0';
```

Inspect at least these fields when present:

- `reimb_bill_code`
- `voucher_id`
- `send_message`
- `transfer_message`
- `status` / `send_status` / `transfer_status`
- `create_time` / `update_time`

If no row is found, report that the voucher log is missing and suggest checking whether the upstream conversion task was created.

### 3. Route by Error Message

- Use `send_message` first for accounting-send failures.
- Use `transfer_message` first for conversion failures.
- If either field contains a known error, load `references/voucher-failure-rules.md` and follow that rule.
- If the error is unknown, summarize the exact message, collect the key voucher ids, and suggest adding a new rule to the reference file.

### 4. Query Voucher Entries When Needed

For rules that need entry-level evidence:

```sql
select *
from acc_voucher_entry
where voucher_id in ('<voucher_id_1>', '<voucher_id_2>')
  and is_deleted = '0'
order by voucher_id, id;
```

If expected columns differ by environment, first run:

```sql
show columns from acc_voucher_entry;
```

### 5. Produce the Operations Report

Use this concise structure:

```text
诊断结论:
<one-line conclusion per bill>

关键证据:
<voucher log fields and entry checks that led to the conclusion>

建议处理:
<safe handling steps, config/data owner, or proposed SQL if needed>

仍需确认:
<only include if a business choice or missing evidence blocks the final answer>
```

Avoid long raw dumps. Quote only the fields that explain the failure.

## References

- `references/voucher-failure-rules.md`: Known voucher failure messages and diagnostic decision trees.
