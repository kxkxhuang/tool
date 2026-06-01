## 1. Architecture Design
纯前端应用，无需后端服务，数据处理在浏览器端完成

```mermaid
flowchart LR
    A["用户浏览器"] --> B["HTML/CSS/JS"]
    B --> C["XLSX库（解析Excel）"]
    B --> D["Canvas（粒子背景）"]
    B --> E["CSS动画（抽奖效果）"]
```

## 2. Technology Description
- **Frontend**: 原生 HTML5 + CSS3 + JavaScript (ES6+)
- **Excel解析**: SheetJS (xlsx) 库，通过CDN引入
- **构建工具**: 无需构建工具，直接使用原生代码
- **后端**: 无，纯前端应用
- **数据库**: 无，使用浏览器内存存储

## 3. Route Definitions
无路由，单页应用

## 4. API Definitions (if backend exists)
不适用

## 5. Server Architecture Diagram (if backend exists)
不适用

## 6. Data Model (if applicable)
不适用
