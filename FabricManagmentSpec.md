## 📋 系統規格說明書

### 🎯 功能需求
1. 登入頁面 - 使用 Email 與密碼進行身份驗證
2. 登入功能 - 實作完整的身份驗證流程
3. 使用者列表頁面 - 登入後可查看系統使用者清單
4. 技術架構 - ASP.NET Core MVC + PostgreSQL

### 🔒 資安合規設計
1. 密碼安全
- 使用 BCrypt 進行密碼雜湊，不可逆加密
- 密碼複雜度驗證（至少8位，包含大小寫字母、數字、特殊字元）
- 密碼不得與使用者名稱相同

2. 身份驗證安全
- 使用 ASP.NET Core Identity 框架
- JWT Token 或 Session 管理
- 登入失敗次數限制（5次失敗後鎖定15分鐘）
- 密碼重試間隔（防止暴力破解）

3. 資料庫安全
- 使用 Entity Framework Core 防止 SQL Injection
- 參數化查詢
- 敏感資料加密存儲

4. 傳輸安全
- 強制 HTTPS
- 設定安全 Cookie（HttpOnly, Secure, SameSite）
- CSRF 保護

5. 會話管理
- 會話超時機制（30分鐘無活動自動登出）
- 登出時清除所有會話資料
- 防止會話固定攻擊

## 🏗️ 技術實作架構

### 資料庫設計
```SQL

-- Users 表
CREATE TABLE Users (
    Id UUID PRIMARY KEY,
    Email VARCHAR(255) UNIQUE NOT NULL,
    PasswordHash VARCHAR(255) NOT NULL,
    FirstName VARCHAR(100),
    LastName VARCHAR(100),
    IsActive BOOLEAN DEFAULT true,
    CreatedAt TIMESTAMP DEFAULT NOW(),
    LastLoginAt TIMESTAMP,
    FailedLoginAttempts INTEGER DEFAULT 0,
    LockedUntil TIMESTAMP
);

-- UserRoles 表（未來擴展用）
CREATE TABLE UserRoles (
    Id UUID PRIMARY KEY,
    UserId UUID REFERENCES Users(Id),
    RoleName VARCHAR(50) NOT NULL
);

```

專案結構
```
WebApplication1/
├── Controllers/
│   ├── AccountController.cs      # 登入/登出控制器
│   ├── HomeController.cs         # 首頁控制器
│   └── UsersController.cs        # 使用者列表控制器
├── Models/
│   ├── User.cs                   # 使用者模型
│   ├── LoginViewModel.cs         # 登入視圖模型
│   └── UserListViewModel.cs      # 使用者列表視圖模型
├── Views/
│   ├── Account/
│   │   ├── Login.cshtml          # 登入頁面
│   │   └── AccessDenied.cshtml   # 存取拒絕頁面
│   ├── Users/
│   │   └── Index.cshtml          # 使用者列表頁面
│   └── Shared/
│       └── _Layout.cshtml        # 主版面
├── Services/
│   ├── IAuthService.cs           # 身份驗證服務介面
│   └── AuthService.cs            # 身份驗證服務實作
├── Data/
│   ├── ApplicationDbContext.cs   # 資料庫上下文
│   └── Migrations/               # 資料庫遷移檔案
└── Program.cs                    # 應用程式入口點
```

## 🔧 實作步驟

### 第一階段：基礎架構設定
1. 安裝必要 NuGet 套件
2. 設定 PostgreSQL 連線
3. 建立資料庫模型
4. 設定 Entity Framework

### 第二階段：身份驗證系統
1. 實作密碼雜湊功能
2. 建立登入/登出控制器
3. 實作會話管理
4. 加入安全 Cookie 設定

### 第三階段：使用者介面
1. 設計登入頁面
2. 實作使用者列表頁面
3. 加入導航功能
4. 實作權限控制

### 第四階段：安全強化
1. 實作登入失敗限制
2. 加入 CSRF 保護
3. 設定安全標頭
4. 實作日誌記錄

## 🛡️ 資安合規檢查清單
✅ 密碼雜湊（BCrypt）
✅ HTTPS 強制
✅ 安全 Cookie 設定
✅ CSRF 保護
✅ SQL Injection 防護
✅ 登入失敗限制
✅ 會話超時
✅ 輸入驗證
✅ XSS 防護
✅ 敏感資料加密
📦 需要安裝的套件

```Csharp

<PackageReference Include="Microsoft.EntityFrameworkCore" Version="9.0.0" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="9.0.0" />
<PackageReference Include="BCrypt.Net-Next" Version="4.0.3" />
<PackageReference Include="Microsoft.AspNetCore.Authentication.Cookies" Version="9.0.0" />
<PackageReference Include="Microsoft.AspNetCore.Mvc" Version="9.0.0" />

```

這個規格特別注重了資安合規性，包括密碼安全、身份驗證、資料庫安全和傳輸安全。


