# quick-toshihiko

基于 [Toshihiko](https://github.com/mapleincode/Toshihiko) 的 MySQL 快速接入层：用简写字段配置 + 目录约定批量初始化数据库与模型，按名称获取模型即可使用。

## 安装

```bash
npm install quick-toshihiko --save
```

## 快速开始

```javascript
const { initDBs, getModel, TYPE } = require('quick-toshihiko');

// 1. 初始化数据库连接（mysql2 连接参数 + name）
//    密码请从环境变量等安全渠道读取，切勿硬编码
initDBs([
  {
    name: 'mydb',            // 数据库别名，对应 models 目录下的子目录名
    dbType: 'mysql',         // 可省略，默认 mysql
    host: 'localhost',
    port: 3306,
    user: 'root',
    password: process.env.DB_PASSWORD,
    database: 'mydb',
  },
], './models');

// 2. 获取模型（Toshihiko Model），之后按 Toshihiko 的 API 使用
const User = getModel('user', 'mydb');
const user = await User.where({ id: 1 }).findOne();
```

### 目录约定

`modelRoot`（如 `./models`）下按**数据库别名**建子目录，目录内放置 `.js` 模型文件（支持再嵌套一层子目录，隐藏文件会被跳过）：

```
models/
└── mydb/
    ├── user.js
    └── order.js
```

### 模型文件格式

每个模型文件导出 `config`（`[表名, 字段配置, 选项]`），其余导出的函数会被绑定到模型上作为自定义方法：

```javascript
// models/mydb/user.js
module.exports = {
  config: [
    'user',
    [
      'id,i',              // 第一个字段默认作为主键（setPrimaryKey: true）
      'userName,s',        // 驼峰属性名自动映射为 snake_case 列名 user_name
      'age,i,$t',          // $t 表示 allowNull: true
      ['email', 'email_address', 's'],  // [属性名, 列名, 类型]
      'createdAt,d',
    ],
    { allowNullGlobal: true },
  ],

  // 自定义方法：this 绑定为模型
  async findByName(name) {
    return this.where({ userName: name }).findOne();
  },
};
```

### 字段简写规则（quickConfig）

每行格式：`名称[,类型[,allowNull/默认值[,默认值[,其他配置对象]]]]`，字符串按逗号拆分，也可写成数组。

- 类型简写：`s`=String、`i`=Integer、`f`=Float、`d`=Datetime、`b`=Boolean、`j`=Json（也可直接写 `String` 等全名，或 Toshihiko `Type` 对象）；
- `$t` / `true` 表示 `allowNull: true`，`$f` / `false` 表示 `allowNull: false`；其他值视为 `defaultValue`；
- 选项：`setPrimaryKey`（默认 `true`，把第一个字段设为主键）、`allowNullGlobal`（非主键字段统一 `allowNull: true`）；
- 字段也可以直接传 Toshihiko 标准 schema 对象数组（跳过简写解析）。

## API

| 导出 | 说明 |
|------|------|
| `initDBs(dbConfigs, modelRoot?, initOptions?)` | 初始化数据库与模型；`dbConfigs` 为单个配置或数组 |
| `getModel(name, dbName?)` | 获取 Toshihiko Model；不带 `dbName` 时需开启 `saveTableWithNoDB` |
| `getQuickModel(name, dbName?)` | 获取 QuickModel 包装（`.get()` 取模型，`.getName()` / `.getDBName()`） |
| `getDB(dbName)` | 获取 QuickDB 实例（`.get(tableName)` / `.define(...)` / `.quickDefine(...)`） |
| `model.get(name, dbName?)` | `getModel` 的别名 |
| `db.init(...)` | `initDBs` 的别名 |
| `TYPE` | Toshihiko 的 `Type` 字段类型 |

### initOptions

| 选项 | 默认 | 说明 |
|------|------|------|
| `saveTableWithNoDB` | `false` | 额外按裸模型名注册（`getModel('user')` 可用）；同名模型会抛出重复注册错误。默认仅按 `dbName.modelName` 注册 |

## 注意事项

- 模型即 Toshihiko Model，查询 / 更新 / Yukari 用法见 [Toshihiko 文档](https://github.com/mapleincode/Toshihiko/tree/master/docs)。
- **安全**：继承 Toshihiko 的安全约束——update / where 中 `{{...}}` raw 表达式会原样拼接进 SQL，**禁止将用户输入拼接进 raw 表达式或 update 值**，外部输入一律作为普通字段值传入（会被转义）。
- 模型名 / 表名重复注册会抛错；`initDBs` 可多次调用追加数据库，但同名模型冲突时请检查配置。
- 连接参数中的 `showSql: true` 由 Toshihiko 处理，会在控制台打印执行的 SQL，便于调试。

## License

ISC