# Assistant Frontend

一个现代化的助手前端应用，基于 React + TypeScript 构建。

## 功能特性

- 首页：应用入口和导航
- 助手页面：会话列表和聊天界面
- 调用后端 API 获取会话数据

## 开发

```bash
npm install

npm run dev

npm run build
```

## API 配置

默认 API 地址：`http://127.0.0.1:9000`

### 请求头

- `X-User-ID`: 用户 ID
- `X-Device-ID`: 设备 ID

### 接口

- `GET /v1/threads` - 获取会话列表
