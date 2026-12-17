# SplitTableEngine

SQL Server 分表工具：按你指定的规则把一条数据写到对应的子表里，支持热表和归档表，并把旧数据搬到归档表。

A split-table (sharding) helper for SQL Server: rows are routed to a child table by a rule you supply in C#. It supports hot and archive tables, look-up by primary key, and a job that moves old rows into the archive tables.

## 用法

```csharp
// 建表配置：连接字符串、逻辑表名、分表函数（根据实体算出表名后缀）、排序比较器
var config = TableConfigFactory.CreateTableDescriptor(
    connectionString, "messages",
    (entity, suffix) => /* 根据实体计算表名后缀 */ "",
    null, null);

var table = new SplitTable(config);

table.Insert(entity);                                   // 写入对应的子表
table.Update(entity);                                   // 更新
var row = table.FindByID(pkId, includeArchiveTable: true); // 按主键查找，找不到时继续查归档表
```

分表规则是一个 `Func<object, string, string>`，参数是实体和一个字符串，返回用来决定表名的值，所以想按日期、按用户还是按别的字段分表都可以自己定。

## 目录结构

`Code/SplitTableEngine/SplitTableEngine/` 是一个类库：

| 文件 | 内容 |
|---|---|
| `SplitTable.cs` | 对外入口：`Insert`、`Update`、`FindByID` |
| `TableOperator.cs` | 计算实际表名，以及各子表上的增、改、查 |
| `TableConfig.cs`、`TableConfigFactory.cs`、`SplitTableConfigHelper.cs` | 表配置及其读取 |
| `SplitType.cs`、`SplitMethod.cs`、`SelectOption.cs` | 分表方式、查询选项等枚举 |
| `Jobs/ArchiveTableJob.cs` | 归档任务：把热表里的旧数据搬到归档表 |
| `Extentions.cs`、`SqlUtil.cs` | 辅助方法 |

## 怎么用

这是一个类库，没有单独的可运行程序。用 Visual Studio 打开 `Code/SplitTableEngine/SplitTableEngine.sln` 编译后，在项目里引用生成的 dll。仓库里没有示例程序和建表脚本，调用方式可以参考上面的用法和 `TableOperator.cs`。

## 注意

- 只面向 SQL Server（使用 `System.Data.SqlClient`）。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
