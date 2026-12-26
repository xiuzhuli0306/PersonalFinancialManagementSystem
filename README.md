# Personal Financial Management System

个人收支与预算管理平台：通过账单记录、预算提醒、数据可视化和 AI 账单识别功能，降低手工记录成本。

## Key features

| Module | Function |
| --- | --- |
| Finance records | Track income and expenses by category |
| Budget management | Manage budgets and usage alerts |
| Analytics | Visualize transaction data and trends |
| AI bill recognition | Upload bill images for recognition |
| Account management | Sign-in, user roles and profile management |
| Reports and files | Export records and manage uploads |

## Tech stack

- **Frontend:** Vue 3, Vite, Element Plus, Pinia, Axios, ECharts.
- **Backend architecture:** Java 17, Spring Boot, MyBatis-Plus, MySQL, JWT, Apache POI and Aliyun OSS (as described in the original project documentation).

## Repository scope

This repository contains the frontend implementation, including administrative views for finance records, budgets, analytics and bill recognition. The connected backend and its services are required for full functionality; backend source code is not included here.

## Run locally

```bash
npm install
npm run dev
```

Configure the API endpoint for your own authorized backend before using the project. Do not include real account credentials or financial records in a public repository.

Production frontend build:

```bash
npm run build
```

The frontend has not been independently run as part of this documentation update.
