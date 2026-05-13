# Voucher Failure Rules

Use this file after `acc_voucher_log.send_message` or `acc_voucher_log.transfer_message` has been inspected.

## 交易货币余额凭证错误

### Trigger

Use this rule when `send_message` contains:

```text
交易货币余额凭证错误
```

### Diagnostic Steps

1. Query voucher entries by `voucher_id`.

```sql
select *
from acc_voucher_entry
where voucher_id = '<voucher_id>'
  and is_deleted = '0'
order by id;
```

2. Check whether any entry has an empty `subject_code`.

If `subject_code` is empty:

- Return `acc_voucher_log.transfer_message` when it is not empty.
- Conclude that the failure is likely caused by conversion/template subject matching, not the final accounting send.
- Suggest checking voucher template field configuration and subject mapping data.

3. If all `subject_code` values are present, check credit-side supplier auxiliary accounting.

If the credit-side entry should carry supplier auxiliary accounting but `vendor_code` is empty:

- Conclude: `供应商辅助核算为空`.
- Suggest checking the source bill supplier field, field mapping, and voucher template auxiliary-accounting configuration.

4. If neither condition matches, continue with the unresolved checks.

### Unresolved Checks To Add Later

- Whether debit and credit original-currency amounts are balanced.
- Whether transaction currency code is missing or inconsistent across entries.
- Whether accounting system requires auxiliary dimensions beyond supplier.
- Whether the specific payable subject requires mandatory vendor auxiliary accounting.

### Output Template

```text
诊断结论:
<bill_no> 记账失败原因是 <subject missing / supplier auxiliary missing / unresolved transaction currency balance issue>.

关键证据:
send_message 包含“交易货币余额凭证错误”；voucher_id=<voucher_id>；<entry evidence>.

建议处理:
<template/subject mapping/supplier mapping handling advice>.
```

## Unknown Error

When no known rule matches:

1. Quote the shortest useful fragment from `send_message` or `transfer_message`.
2. Retrieve voucher entries only if the message implies entry-level data.
3. Give a conservative diagnosis and state that this should be added as a new rule after manual confirmation.
