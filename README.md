# AI-Medical-Assistant
基于 LangChain4j 的智能医疗助手系统，这是一个使用 Java + Spring Boot 3.2.6 和 LangChain4j 框架构建的 AI 智能对话系统。项目集成了阿里云通义千问大模型，实现了以下核心功能： 智能对话：支持流式输出的多轮对话，具备记忆能力 RAG 知识库：通过向量数据库（Pinecone）实现医院信息、科室资料等文档的智能检索问答 工具调用：支持预约挂号等功能调用 会话管理：使用 MongoDB 存储聊天记忆，MySQL 存储业务数据 前后端分离：提供 RESTful API 接口，配套 Vue 前端界面 技术栈：Spring Boot 3.2.6、LangChain4j 1.0.0-beta3、MyBatis-Plus、MongoDB、MySQL
