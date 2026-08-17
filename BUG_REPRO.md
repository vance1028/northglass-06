# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

巡护车辆已有预约在 10:00 结束时，新班次从 10:00 开始仍被判定为冲突并进入等待队列，尽管两个时间窗口没有实际重叠。请修复，使首尾相接的预约可以同时生效，同时继续阻止真正重叠的时间段。

## 含 Bug 版本

- 仓库：vance1028/northglass-06
- 仓库地址：https://github.com/vance1028/northglass-06.git
- parent SHA：b6bedad90a9caee8df1ee08e79cc68ceb83442d9

## 复现步骤

```bash
git clone -- https://github.com/vance1028/northglass-06.git bug-repro
cd bug-repro
git checkout --detach b6bedad90a9caee8df1ee08e79cc68ceb83442d9
go test ./internal/store -run TestStore_AdjacentReservationsDoNotConflict -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/store -run TestStore_AdjacentReservationsDoNotConflict -count=1 -v
=== RUN   TestStore_AdjacentReservationsDoNotConflict
    store_test.go:131: adjacent reservation should be active without conflict: status="waiting" conflict=&{ID:rsv-1 ResourceID:vehicle-1 ShiftID:shift-a StartTime:2026-08-16 08:00:00 +0000 UTC EndTime:2026-08-16 10:00:00 +0000 UTC Status:active SubmittedAt:2026-08-16 08:00:00 +0000 UTC}
--- FAIL: TestStore_AdjacentReservationsDoNotConflict (0.00s)
FAIL
FAIL	patrolstation/internal/store	0.005s
FAIL

```

stderr：

```text
warning: internal/store/store_test.go has type 100755, expected 100644
warning: internal/store/store_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/store -run TestStore_AdjacentReservationsDoNotConflict -count=1 -v
=== RUN   TestStore_AdjacentReservationsDoNotConflict
    store_test.go:131: adjacent reservation should be active without conflict: status="waiting" conflict=&{ID:rsv-1 ResourceID:vehicle-1 ShiftID:shift-a StartTime:2026-08-16 08:00:00 +0000 UTC EndTime:2026-08-16 10:00:00 +0000 UTC Status:active SubmittedAt:2026-08-16 08:00:00 +0000 UTC}
--- FAIL: TestStore_AdjacentReservationsDoNotConflict (0.02s)
FAIL
FAIL	patrolstation/internal/store	0.252s
FAIL

```

stderr：

```text
warning: internal/store/store_test.go has type 100755, expected 100644
warning: internal/store/store_test.go has type 100755, expected 100644

```

## 通过条件

定向测试证明相邻时间窗口不冲突，现有真实重叠预约仍进入等待队列；internal/store、全量测试、构建和 vet 全部通过。
