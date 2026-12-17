# logs — 简单高效的 golang 结构化日志库

[English](README.md)

需要 Go 1.24 或更高版本。

## 特性

- **四级日志**：`DEBUG` `INFO` `WARN` `ERROR`（数值对齐 `log/slog`：-4/0/4/8）
- **自建实例或全局默认**：`logs.New(w)` 或直接用包级函数
- **结构化字段链**：`With().Str("k","v").Int("n",1).Info()`
- **命名空间 (Trace)**：`Trace("api").Info()` → `trace=api`
- **链路追踪**：`TraceCtx` / `TraceId` / `Ctx`
- **自动接管标准库** `log` 和 `slog`：包级实例在初始化时接管。`New()` 默认也会接管，可用 `WithHijack(false)` 避免该实例改变标准库配置。
- **兼容标准库签名**：`Print/Printf/Println`
- **写入文件**：按天切分，可设最大保留天数/单文件大小；可选控制台输出和按天归档压缩
- **高性能**：快速路径使用 `sync.Pool` 复用 buffer，具体分配取决于字段和格式化方式

> **版本说明**：v0.12.x 需要 **Go 1.24+**。  
> Go 1.20 用户请使用 **v0.11.x**（`go get github.com/zxysilent/logs@v0.11.x`）。

---

## 快速开始

```go
package main

import (
    "context"
    stdlog "log"

    "github.com/zxysilent/logs"
)

func main() {
    // === 默认全局实例 ===
    logs.SetLevel(logs.LevelDebug) // 开发环境 LevelDebug，线上 LevelInfo
    logs.SetCaller(true)
    logs.Info("hello world")

    // === 命名空间 (Trace) ===
    apiLog := logs.Trace("api")
    apiLog.Info("server started")                  // trace=api
    ctx := logs.TraceCtx(context.Background(), "req-1")
    apiLog.Ctx(ctx).Info("handle")                 // trace=api.req-1

    // === 结构化字段 ===
    logs.With().
        Str("user", "alice").
        Int("age", 30).
        Info("user login")

    // === 链路追踪 ===
    ctx = logs.TraceCtx(context.Background())
    logs.Ctx(ctx).Str("op", "query").Debug("trace")

    // === 标准库兼容 ===
    logs.Print("stdlib", "message")                // msg=stdlibmessage
    logs.Printf("stdlib %s", "format")             // msg=stdlib format
    stdlog.Println("auto hijacked to logfmt")      // 包级实例已接管

    // === 自定义实例 (文件输出) ===
    // 自定义实例 caller skip 已自动对齐，若封装在辅助函数中需加 WithSkip(1)
    applog := logs.New(nil,
        logs.WithFile("./logs/app.log"),
        logs.WithMaxAge(14), logs.WithMaxSize(64),
        logs.WithCompress(true),
    )
    defer applog.Close()
    applog.Info("app started")
}
```

---

## API 参考

### 日志等级

数值对齐 `log/slog`（越大越严重）。

| 常量 | 值 | 说明 |
|------|-----|------|
| `logs.LevelDebug` | -4 | 调试 |
| `logs.LevelInfo` | 0 | 常规 |
| `logs.LevelWarn` | 4 | 警告 |
| `logs.LevelError` | 8 | 错误 |
| `logs.LevelMute` | 20241020 | 关闭全部输出（哨兵） |

> 旧名 `LDEBUG` / `LINFO` / `LWARN` / `LERROR` / `LNONE` 已废弃，后续主版本移除。

`ParseLevel` 将字符串（大小写不敏感）转为 `Level`：
```go
logs.ParseLevel("debug")  // LevelDebug
logs.ParseLevel("WARN")   // LevelWarn
logs.ParseLevel("OFF")    // LevelMute
// 接受: D/DBG/DEBUG/-4, I/INF/INFO/0, W/WRN/WARN/WARNING/4, E/ERR/ERROR/8, OFF/NONE/MUTE
```

### 全局函数（操作默认实例）

> **注意**：`Set*` 函数应在日志输出启动前一次性配置完成。
> **不建议运行时修改** — 配置写入无同步机制，与日志输出并发调用会导致未定义行为。
> 推荐在初始化阶段完成所有设置，运行期使用不可变的 `New()` 实例。

```go
logs.SetLevel(lv Level)                             // 设置等级
logs.SetCaller(b bool)                              // 开启/关闭调用行号
logs.SetSep(sep ...string)                          // 路径分隔符，默认 "/"（取最靠后的匹配）
logs.SetSkip(skip int)                              // 额外跳帧
logs.SetOutput(out io.Writer)                       // 设置输出
logs.SetFile(path string)                           // 设置文件输出
logs.SetMaxAge(ma int)                              // 最大保留天数，默认 64
logs.SetMaxSize(ms int64)                           // 单文件最大容量(MiB)，默认 64
logs.SetConsole(b bool)                             // 同时输出控制台 (推荐)
logs.SetCompress(b bool)                            // 将较旧备份按天归档为 tar.gz，默认关闭
logs.SetTrace(trace string)                          // 设置默认实例命名空间
logs.Close() error                                  // 关闭

// 输出
logs.Debug(args ...any)
logs.Debugf(format string, args ...any)
logs.Info(args ...any)
logs.Infof(format string, args ...any)
logs.Warn(args ...any)
logs.Warnf(format string, args ...any)
logs.Error(args ...any)
logs.Errorf(format string, args ...any)

// 标准库兼容
logs.Print(args ...any)
logs.Println(args ...any)
logs.Printf(format string, args ...any)

// 字段链 / 追踪
logs.With(trace ...string) *fielder
logs.Ctx(ctx context.Context) *fielder

// 命名空间 / 子 Logger
logs.Trace(trace string) *Logger     // 替换命名空间的子 Logger
logs.Clone(trace ...string) *Logger  // 纯复制（无参）或追加 trace（有参）
```

### Logger（自建实例）

**推荐使用包级默认实例**，无需初始化且 caller skip 已正确对齐。

`New` 创建的 Logger 通过函数式选项一次性配置，之后**不可变**（没有 `Set*` 方法）。
如需运行期修改配置，请使用包级默认实例。

```go
// 用选项构造（out 为 nil 时 Discard）
w := os.Stderr
l := logs.New(w,
    logs.WithLevel(logs.LevelDebug),
    logs.WithCaller(true),
    logs.WithSep("/internal", "/"),
    logs.WithSkip(0),
    logs.WithHijack(false), // 避免此实例接管 log 和 slog
)

// 如果自建实例被封装在辅助函数中，需增加 WithSkip(1)
// 以保证 caller 指向实际调用位置
helper := func(msg string) {
    l.Info(msg)
}
_ = logs.New(w, logs.WithCaller(true), logs.WithSkip(1))
_ = helper // 调用 helper("msg") 时 caller 指向 helper 的调用者

// 文件输出由 Logger 管理；压缩需显式开启
fl := logs.New(nil,
    logs.WithFile("app.log"), logs.WithMaxAge(14), logs.WithMaxSize(64),
    logs.WithCompress(true),
)
defer fl.Close()
l.Debug(...)  l.Debugf(...)  l.Info(...)  l.Infof(...)
l.Warn(...)   l.Warnf(...)   l.Error(...) l.Errorf(...)
l.Print(...)  l.Println(...) l.Printf(...)
l.With(trace ...string) *fielder   l.Ctx(ctx) *fielder
l.Trace(trace string) *Logger      // 命名空间子 Logger（共享根配置）
l.Clone(trace ...string) *Logger // 纯复制（无参）或追加 trace（有参），共享根配置
```

请将 `WithFile` 放在 `WithMaxAge`、`WithMaxSize`、`WithConsole` 和 `WithCompress` 之前。尚未配置文件时，这些选项会被忽略。

`WithCompress(true)` 将最近 7 个自然日（含当天）之外的备份按天打包为 `.tar.gz`。该功能默认关闭，仅在 `maxage > 7` 时启用归档。清理和归档在跨日写入时异步触发。

### 命名空间 / 子 Logger

`Trace`/`Clone` 派生共享父级根 `Config` 的子 `Logger`。

```go
api := logs.Trace("api")         // *Logger，trace=api（替换）
api.Clone("pay")                 // *Logger，trace=api.pay（追加）
api.Debug(...)  api.Info(...)  api.Warn(...)  api.Error(...)  api.Print(...)
api.With() *fielder              // 派生一次性 fielder，继承 attr+trace
api.Ctx(ctx context.Context) *fielder
// trace = ns（无 ctx）或 ns.trace（有 ctx）

// 将字段链固化为持久、可复用、并发安全的 *Logger：
base := logs.With().Str("svc", "api").Int("pid", 1).Group() // *Logger
base.Info("started")             // svc=api pid=1，不释放，可复用
base.With().Int("uid", 9).Info("login")
```

### fielder（结构化字段 + 输出控制）

```go
// 字段
fl.Str(key, val string)          fl.Stringer(key string, val fmt.Stringer)
fl.Bytes(key string, val []byte) fl.Err(err error)    fl.IfErr(err error)
fl.Bool(key string, b bool)
fl.Int(key string, i int)        fl.Int8(key, i int8)   fl.Int16(key, i int16)
fl.Int32(key, i int32)           fl.Int64(key, i int64)
fl.Uint(key, i uint)             fl.Uint8(key, i uint8) fl.Uint16(key, i uint16)
fl.Uint32(key, i uint32)         fl.Uint64(key, i uint64)
fl.Float32(key string, f float32) fl.Float64(key string, f float64)
fl.Time(key string, t time.Time) fl.Dur(key string, d time.Duration)
fl.Any(key string, i any)        fl.Raw(key string, b []byte)

// 控制
fl.If(b bool)                    // 条件输出
fl.Caller(b bool)                // 每条单独控制 caller

// 固化为可复用的 *Logger
fl.Group() *Logger                    // 持久化字段链（无需手动释放）

// 终端方法（一个 fielder 只输出一次，之后即被回收）
fl.Debug(args ...any)   fl.Debugf(format string, args ...any)
fl.Info(args ...any)    fl.Infof(format string, args ...any)
fl.Warn(args ...any)    fl.Warnf(format string, args ...any)
fl.Error(args ...any)   fl.Errorf(format string, args ...any)
```

#### 一个 fielder 只能输出一次

`*fielder` 是池化的一次性构建器：第一次调用终结方法（`Info`、`Errorf`、`Group` 等）
就会把它归还池中。一个 fielder 只能输出一次，二次输出会重复归还并可能破坏内部池。
每行调用一次 `With()`，或先用 `Group()` 固化字段。

```go
// ❌ fl 在第一次调用后已被回收，第二行没有 req=id
fl := logs.With().Str("req", id)
fl.Info("begin")
fl.Info("end")

// ✅ 每行都新建一个 fielder
logs.With().Str("req", id).Info("begin")
logs.With().Str("req", id).Info("end")

// ✅ 同一组字段要多行输出，用 Group 固化成 *Logger
base := logs.With().Str("req", id).Group()
base.Info("begin")
base.Info("end")
base.With().Int("step", 2).Info("step")
```

`Group()` 同样是终结方法：之后请使用返回的 `*Logger`，而不是原 fielder。

### 链路追踪

```go
ctx := logs.TraceCtx(context.Background())          // 生成新 trace
ctx = logs.TraceCtx(context.Background(), "myid")   // 使用指定 id
ctx = logs.TraceCtx(ctx, "child")                   // 追加 → myid.child
ctx = logs.TraceCtx(ctx)                            // 复用已有 trace
traceId := logs.TraceOf(ctx)                        // 读取 trace
id := logs.TraceId()                                // 独立生成 trace id
```

### 标准库集成

```go
// New() 默认接管 log 和 slog，将输出转换为 logfmt
// prefix 自动作为日志 namespace
stdlog.SetPrefix("myprefix")
_ = logs.New(os.Stderr)       // 接管时读取 prefix → trace=myprefix
stdlog.Println("hello")       // 输出包含 level=INF trace=myprefix msg=hello

// Print 兼容 — 包级 Print/Printf/Println → logfmt
logs.Print("a", "b")          // msg=ab
logs.Printf("%s:%d", "k", 1)  // msg=k:1
```

默认接管后可直接调用 `slog.Info`。需要单独的 `slog.Logger` 时，可使用 `slog.New(logger.SlogHandler())`。

---

## 输出格式（logfmt）

```
time=2026-01-01T12:00:00.000 level=INF msg="hello world"
time=2026-01-01T12:00:00.000 level=INF trace=api.req-1 caller=/main.go:42 user=alice msg=login
time=2026-01-01T12:00:00.000 level=ERR trace=api error="something failed" msg="request failed"
```

- `time` / `level` 始终存在
- `trace` — 有链路/命名空间时存在
- `caller` — 开启 `SetCaller(true)` 或 `WithCaller(true)` 时存在（`file:line`）
- `error` — 调用 `Err/IfErr` 时存在

---

## xorm 集成

```go
db.AddHook(&repoHook{showSql: true})

type repoHook struct { showSql bool }

func (rh *repoHook) BeforeProcess(ctx *contexts.ContextHook) (context.Context, error) {
    return ctx.Ctx, nil
}

func (rh *repoHook) AfterProcess(ctx *contexts.ContextHook) error {
    if ctx.Err != nil {
        logs.Ctx(ctx.Ctx).Err(ctx.Err).Str("SQL", ctx.SQL).
            Any("args", ctx.Args).Dur("dur", ctx.ExecuteTime).Error()
    } else if ctx.ExecuteTime > 200*time.Millisecond {
        logs.Ctx(ctx.Ctx).Str("SlowSQL", ctx.SQL).
            Any("args", ctx.Args).Dur("dur", ctx.ExecuteTime).Warn()
    } else if rh.showSql {
        logs.Ctx(ctx.Ctx).Str("SQL", ctx.SQL).
            Any("args", ctx.Args).Dur("dur", ctx.ExecuteTime).Debug()
    }
    return ctx.Err
}
```

---

## 性能

```
pkg: github.com/zxysilent/logs
cpu: 12th Gen Intel(R) Core(TM) i5-12500H
count: 3 轮平均值

BenchmarkDisabled         1.0 ns/op,   0 B/op, 0 allocs   // 过滤快速路径
BenchmarkParallelSimple    12 ns/op,   0 B/op, 0 allocs   // 并行裸输出
BenchmarkParallelSpan      62 ns/op,   0 B/op, 0 allocs   // 并行 Trace+输出
BenchmarkParallel          60 ns/op,   0 B/op, 0 allocs   // 并行 With 7 字段
BenchmarkSimple            50 ns/op,   0 B/op, 0 allocs   // 基础 Info()
BenchmarkError            106 ns/op,   0 B/op, 0 allocs   // Error 日志
BenchmarkInfof            100 ns/op,  16 B/op, 1 allocs   // 格式化输出
BenchmarkWith5Fields      187 ns/op,   0 B/op, 0 allocs   // 5 个结构化字段
BenchmarkWith10Fields     289 ns/op,   0 B/op, 0 allocs   // 10 个结构化字段
BenchmarkSimpleCaller     284 ns/op,   0 B/op, 0 allocs   // Info + caller
BenchmarkParallelFile     309 ns/op,   0 B/op, 0 allocs   // 并行写入文件
```


## 灵感来源

[zerolog](https://github.com/rs/zerolog/)
