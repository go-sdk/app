# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 项目定位

- 本仓库是 `go-sdk/core`、`go-sdk/database`、`go-sdk/server` 和 `go-sdk/taskkit` 的应用集成层。
- 包初始化只登记声明，不连接数据库、不执行迁移、不监听端口。
- `Run` 统一完成日志、数据库、迁移、业务初始化和服务生命周期。
- 本仓库提供约定和组合，不复制下层 SDK 已有能力。

- 优先保持公开 API 简洁、行为统一和向后兼容。
- 代码注释、维护文档和面向使用者的说明统一使用简体中文。

## 设计约束

- 默认配置由 `core/config` 管理，配置键统一使用 `app.*`、`database.*`、`server.*` 和 `auth.*`。
- 数据库由本包读取 `database.driver` 和 `database.dsn` 后初始化，通过 `DB` 全局访问。
- 对外数据库类型统一使用 `dbx.DB`，本包不得直接暴露 `gorm.DB`。
- 具体数据库驱动由业务项目按需空导入，本包不得隐式导入全部驱动。
- `Register*` 只允许在 `Run` 前调用，适合由业务包的 `init` 完成声明式注册。
- 数据库迁移先于业务初始化执行，业务初始化先于 Server 启动执行。
- 普通 HTTP API 仍由 Proto 和 gRPC Gateway 定义；额外 HTTP 接口通过 `RegisterRoute` 注册。
- 不在日志、错误或文档中输出数据库 DSN、JWT 密钥及其他秘密。

## 验证边界

- 仅对改动文件运行 `gofmt`。确认可离线执行后，用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint` 和 `make test` 都先执行 `go mod tidy`，须获准整理依赖。测试须明确授权。执行的 lint 和测试均应无错误、无警告。
- 测试不得访问真实外部接口、数据库、消息队列、云资源或设备。
