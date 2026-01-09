# Text2SQL：自助式数据报表开发 - LangChain实现

## 项目简介

本项目基于LangChain框架实现了一个Text2SQL系统，能够将自然语言查询转换为SQL语句并执行，专门针对人寿保险业务数据库进行数据查询和分析。该项目展示了如何使用AI大模型实现自助式数据报表开发。

## 功能特性

- **自然语言转SQL**: 支持中文自然语言查询自动转换为SQL语句
- **数据库连接**: 连接到MySQL人寿保险数据库
- **智能查询**: 使用DeepSeek-V3大模型进行语义理解和SQL生成
- **详细日志**: 提供verbose模式的详细执行过程

## 技术架构

### 核心依赖
- **LangChain**: AI应用开发框架
- **SQLDatabaseToolkit**: LangChain数据库工具包
- **DeepSeek-V3**: 通过阿里云DashScope API接入的大语言模型
- **MySQL**: 数据库存储

### 架构流程
1. 用户输入自然语言查询
2. LangChain Agent解析查询意图
3. 调用SQLDatabaseToolkit生成SQL语句
4. 执行SQL查询并返回结果

## 环境配置

### 前置要求
- Python 3.7+
- MySQL数据库访问权限
- 阿里云DashScope API Key

### 依赖安装
```bash
pip install langchain langchain-experimental sqlalchemy pymysql
pip install openai  # 用于接入DashScope API
```

### 环境变量设置
```bash
export DASHSCOPE_API_KEY=your_dashscope_api_key
```

## 使用方法

### 数据库配置
```python
db_user = "student123"
db_password = "student321"
db_host = "rm-uf6z891lon6dxuqblqo.mysql.rds.aliyuncs.com:3306"
db_name = "life_insurance"
```

### 模型配置
```python
llm = ChatOpenAI(
    temperature=0.01,
    model="deepseek-v3",
    openai_api_base="https://dashscope.aliyuncs.com/compatible-mode/v1",
    openai_api_key=api_key
)
```

### 示例查询

1. **获取客户基本信息**
   ```python
   agent_executor.run("获取所有客户的姓名和联系电话")
   ```

2. **查询未支付保费**
   ```python
   agent_executor.run("查询所有未支付保费的保单号和客户姓名。")
   ```

3. **理赔记录查询**
   ```python
   agent_executor.run("找出所有理赔金额大于10000元的理赔记录，并列出相关客户的姓名和联系电话。")
   ```

## 代码结构

### 主要组件

1. **数据库连接模块**
   - 使用SQLDatabase建立MySQL连接
   - 配置数据库连接参数

2. **LLM模型配置**
   - 接入DeepSeek-V3模型
   - 通过DashScope API进行调用

3. **Agent执行器**
   - create_sql_agent: 创建SQL智能体
   - SQLDatabaseToolkit: 提供数据库操作工具

4. **查询执行**
   - 支持自然语言输入
   - 自动生成并执行SQL语句

## 注意事项

1. **安全性**: 数据库密码等敏感信息建议使用环境变量或配置文件管理
2. **API限制**: 注意DashScope API的调用频率和配额限制
3. **数据库权限**: 确保数据库用户具有相应的查询权限
4. **温度参数**: temperature=0.01确保SQL生成的准确性和一致性

## 扩展建议

1. **缓存机制**: 添加查询结果缓存提升性能
2. **错误处理**: 增强SQL执行失败时的错误处理
3. **权限控制**: 根据用户权限限制查询范围
4. **可视化**: 集成数据可视化组件展示查询结果
5. **多数据库支持**: 扩展支持PostgreSQL、SQLite等其他数据库

## 故障排除

1. **连接失败**: 检查数据库地址、端口、用户名密码配置
2. **API错误**: 确认DASHSCOPE_API_KEY环境变量设置正确
3. **SQL语法错误**: 查看verbose输出了解生成过程
4. **编码问题**: 确保Python文件使用UTF-8编码

## 版本信息

- Python版本: 3.7+
- LangChain版本: 当前版本
- DeepSeek-V3模型: 通过DashScope API v1接口