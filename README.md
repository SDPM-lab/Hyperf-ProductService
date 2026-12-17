# Hyperf production_service

Demo service in microservice architecture

以 [Hyperf](https://hyperf.wiki) 3.0 實作的產品（Product）微服務範例。服務透過 JSON-RPC（`hyperf/rpc-multiplex` 多路複用協定）提供產品與庫存相關操作，並註冊到 Consul 供其他服務發現。

> **專案狀態**：最後一次提交為 2023-10-30，之後沒有再更新，目前不再維護。

## 功能

- RPC 服務 `ProducthService`（`app/JsonRpc/ProducthService.php`），發布到 Consul，提供：
  - `index($limit = 10, $offset = 0, $search = "", $isDesc = "desc")`：產品列表，可依名稱搜尋與分頁
  - `show($id)`：取得單一產品
  - `create($name, $description, $price, $amount)`：新增產品並建立庫存
  - `update($id, $name, $description, $price)`：更新產品
  - `delete($id)`：刪除產品
- 資料表：`production`（產品）、`inventory`（庫存）、`history`（庫存異動紀錄），見 `migrations/`；`seeders/` 可填充測試資料。
- `config/routes.php` 也定義了 `/api/v1/products`、`/api/v1/inventory/addInventory`、`/api/v1/inventory/reduceInventory` 等 HTTP 路由，但目前 `config/autoload/server.php` 只啟用 JSON-RPC 伺服器（HTTP 伺服器的設定已被註解），所以在現行設定下這些 HTTP 路由不會對外提供服務。

## 技術組成

| 項目 | 內容 |
| --- | --- |
| 語言 / 執行環境 | PHP >= 8.0、Swoole 5.0（Docker 映像 `hyperf/hyperf:8.1-alpine-v3.18-swoole-v5.0`） |
| 框架 | Hyperf ~3.0 |
| RPC | `hyperf/json-rpc`、`hyperf/rpc-multiplex`，監聽 TCP `9601` |
| 服務治理 | `hyperf/service-governance-consul`，Consul 位址設定為 `http://host.docker.internal:8500` |
| 資料庫 | `docker-compose.yml` 啟動 PostgreSQL 11.12（主機埠 `8310` 對應容器 `5432`） |

## 環境需求

- Docker 與 Docker Compose
- 可由 `http://host.docker.internal:8500` 連到的 Consul（服務啟動時會向 Consul 註冊；位址在 `config/autoload/services.php` 與 `config/autoload/consul.php` 中設定）

## 指令

### 初次部署

初次部署環境請記得建立 `hyperf_project_network` 網路，以利服務間的溝通。

```bash
docker network create hyperf_project_network
```

資料庫連線設定讀取 `.env`（可由 `.env.example` 複製），未設定時的預設值見 `config/autoload/databases.php`。

### 啟動環境

```bash
docker compose up --build
# 或在背景執行
docker compose up -d
```

當你執行 `docker compose up` 後，將自動打開伺服器（`php bin/hyperf.php start`）。

### 初始化資料庫

```bash
docker-compose exec hyperf_product_service php bin/hyperf.php migrate
```

### 執行資料表資料填充

```bash
docker-compose exec hyperf_product_service php bin/hyperf.php db:seed
```

`reset.sh` 會依序執行 `docker-compose down -v`、重新建置並啟動、migrate 與 db:seed。

### 關閉開發環境

```bash
docker-compose down
```

### 其他 Composer 指令

`composer.json` 中定義了以下指令（需在已安裝相依套件的環境，例如容器內執行）：

- `composer test`：以 `co-phpunit` 執行 `test/` 內的測試
- `composer analyse`：以 PHPStan 分析 `app/` 與 `config/`
- `composer cs-fix`：以 php-cs-fixer 格式化程式碼

## 專案結構

```
app/
├── Controller/   # HTTP 控制器（Production、Inventory）
├── JsonRpc/      # RPC 服務 ProducthService 與其介面
├── Listener/     # 以自訂 ip:port 向 Consul 註冊服務等監聽器
└── Model/        # production / inventory / history 資料模型與商業邏輯
config/           # Hyperf 設定（server、services、databases、consul 等）
migrations/       # 資料表遷移
seeders/          # 測試資料填充
test/             # PHPUnit 測試
```

## 授權

本專案以 Hyperf 官方 skeleton 為基礎建立，`LICENSE` 為 MIT License。
