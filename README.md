# React Native Expo Skeleton

基於 Expo SDK 53 與 React Navigation 的 React Native 專案骨架，整合 Redux、Redux Saga、redux-persist、TypeScript 及 Maestro E2E 測試。

## 技術棧

| 類別 | 套件 |
|------|------|
| 框架 | [Expo SDK 53](https://docs.expo.dev/) + React Native New Architecture |
| 路由 | [React Navigation](https://reactnavigation.org/)（Native Stack + Bottom Tabs） |
| 狀態管理 | [Redux](https://redux.js.org/) + [Redux Saga](https://redux-saga.js.org/) + [redux-persist](https://github.com/rt2zz/redux-persist) |
| 安全儲存 | [expo-secure-store](https://docs.expo.dev/versions/latest/sdk/securestore/)（JWT token） |
| 除錯工具 | [redux-devtools-expo-dev-plugin](https://github.com/expo/dev-plugins/tree/main/packages/redux-devtools) |
| E2E 測試 | [Maestro](https://maestro.mobile.dev/) + [EAS Build](https://docs.expo.dev/build/introduction/) |
| CI/CD | [GitHub Actions](https://docs.github.com/en/actions) |
| 語言 | TypeScript（`verbatimModuleSyntax: true`） |

## 快速開始

### 前置需求

- Node.js 22+
- Expo CLI：`npm install -g expo-cli`
- EAS CLI：`npm install -g eas-cli`

### 初始化新專案

```bash
# 給腳本執行權限
chmod +x lastest/init_project.sh lastest/add_packages.sh

# 建立新專案（替換 YourProjectName）
./lastest/init_project.sh YourProjectName
```

初始化腳本會自動：

1. 以 `npx create-expo-app` 建立 Expo 專案
2. 複製 `template/` 內的所有模板檔案到 `src/`
3. 複製 `lastest/tsconfig.json`、`lastest/metro.config.js`、`lastest/eas.json`
4. 執行 `add_packages.sh` 安裝所有必要套件
5. 將專案檔案提升到根目錄
6. 刪除骨架檔案（`lastest/`、`template/`、`README.md`、`docs/`、`CHANGELOG.md`）

### 初始化後的後續步驟

**Step 1 — 更新 `app.json`**

```json
{
  "name": "YourApp",
  "slug": "your-app",
  "ios": {
    "bundleIdentifier": "com.yourcompany.yourapp"
  },
  "android": {
    "package": "com.yourcompany.yourapp"
  }
}
```

**Step 2 — 連結 EAS 專案**

```bash
eas init
```

執行後 `app.json` 會自動加入 `extra.eas.projectId`，GitHub Actions 的 EAS Build 才能正確執行。

**Step 3 — 填入 `e2e/mobile/.env`**

初始化腳本已自動從 `.env.example` 建立 `.env`，填入實際值：

```
APP_ID=com.yourcompany.yourapp
TEST_USERNAME=your_test_account
TEST_PASSWORD=your_test_password
```

**Step 4 — 設定 GitHub Secrets**

前往 `Settings > Secrets and variables > Actions`：

| 名稱 | 說明 |
|------|------|
| `EXPO_TOKEN` | EAS 認證 token（[取得方式](https://expo.dev/settings/access-tokens)） |
| `TEST_USERNAME` | E2E 測試帳號（與 `.env` 一致） |
| `TEST_PASSWORD` | E2E 測試密碼（與 `.env` 一致） |

**Step 5 — 設定 GitHub Variables**

前往 `Settings > Secrets and variables > Actions > Variables`：

| 名稱 | 說明 |
|------|------|
| `ANDROID_APP_ID` | Android App ID（與 `android.package` 一致） |
| `IOS_APP_ID` | iOS Bundle ID（與 `ios.bundleIdentifier` 一致） |

**Step 6 — 替換 mock loginApi**

`src/navigation/store/sagas/authSagas.ts` 中的 `loginApi` 為預留的 mock 實作（帳號 `demo` / 密碼 `password`），需替換為實際 API 呼叫：

```typescript
// 替換這個 mock 函式
async function loginApi(credentials: LoginCredentials): Promise<LoginResponse> {
  const response = await fetch('https://your-api.com/auth/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(credentials),
  });
  if (!response.ok) throw new Error('登入失敗');
  return response.json();
}
```

### 啟動開發伺服器

```bash
npx expo start          # 啟動開發伺服器
npx expo start --ios    # iOS 模擬器
npx expo start --android  # Android 模擬器
```

---

## 專案結構

初始化後，生成的專案結構如下：

```
src/
├── App.tsx                          # 應用程式入口（Redux Provider + PersistGate）
├── assets/
│   ├── fonts/SpaceMono-Regular.ttf
│   └── images/
├── components/
│   ├── Collapsible.tsx
│   ├── ExternalLink.tsx
│   ├── HapticTab.tsx
│   ├── HelloWave.tsx
│   ├── ParallaxScrollView.tsx
│   ├── ThemedText.tsx
│   ├── ThemedView.tsx
│   └── ui/
│       ├── IconSymbol.tsx
│       └── TabBarBackground.tsx
├── constants/
│   └── Colors.ts
├── hooks/
│   ├── useColorScheme.ts
│   └── useThemeColor.ts
└── navigation/
    ├── index.tsx                    # 根導航（條件式路由）
    ├── screens/
    │   ├── ExploreScreen/
    │   ├── HomeScreen/
    │   ├── LoginScreen/
    │   ├── NotFoundScreen/
    │   └── PublicScreen/
    └── store/
        ├── configureStore.ts        # Store 配置（redux-persist + DevTools）
        ├── hooks.ts                 # 型別安全的 Redux Hooks
        ├── constants/
        │   └── actionTypes.ts       # Action 常數
        ├── middlewares/
        │   └── fetchingMiddleware.ts
        ├── reducers/
        │   ├── authReducer.ts
        │   ├── fetchingReducer.ts
        │   ├── initialState.ts
        │   └── index.ts
        └── sagas/
            ├── authSagas.ts
            ├── watcher.ts
            └── index.ts
```

---

## 架構說明

### 導航架構（條件式路由）

根據認證狀態，`src/navigation/index.tsx` 渲染不同的導航堆疊：

```
載入中  →  <ActivityIndicator>

已認證  →  Native Stack
              └── HomeTabs (Bottom Tab)
                    ├── Home
                    └── Explore

未認證  →  Native Stack
              ├── Public（首頁，含前往登入按鈕）
              └── Login
```

### Redux Store 架構

Store 使用 `legacy_createStore` 搭配 `redux-persist`，狀態持久化到 `AsyncStorage`：

```typescript
// src/navigation/store/configureStore.ts
const enhancer = __DEV__
  ? composeWithDevTools(applyMiddleware(...middlewares))
  : compose(applyMiddleware(...middlewares));

export const store = createStore(persistedReducer, enhancer);
export const persistor = persistStore(store);
```

**Reducers：**

| Reducer | 狀態 |
|---------|------|
| `auth` | `{ isAuth, user, message }` |
| `fetching` | `{ pendingActionTypes[] }` |

`fetching` 加入 `persistConfig.blacklist`，不持久化。

**Middlewares：**

```
startFetchingMiddleware → sagaMiddleware → stopFetchingMiddleware
```

`fetchingMiddleware` 追蹤非同步 action（以 `_SUCCESS`/`_ERROR` 結尾）的執行狀態。

### Redux Saga 架構

Saga 使用 watcher 模式：

```typescript
// authSagas.ts 範例
export function* signInSaga({ payload }: { payload: LoginCredentials }) {
  try {
    const response: LoginResponse = yield call(loginApi, payload);
    yield call([SecureStore, SecureStore.setItemAsync], SECURE_TOKEN_KEY, response.token);
    yield put(okSignIn(response));
  } catch (error: any) {
    yield put(errSignIn(error.message));
  }
}
```

JWT token 透過 `expo-secure-store` 存入 iOS Keychain / Android Keystore。

### 型別安全的 Redux Hooks

```typescript
// 使用型別安全的 hooks
import { useAppDispatch, useAppSelector } from '@/navigation/store/hooks';

const dispatch = useAppDispatch();
const isAuth = useAppSelector(state => state.auth.isAuth);
```

### 路徑別名（tsconfig paths）

```typescript
// tsconfig.json 設定
"paths": {
  "@/*":           ["src/*"],
  "@components/*": ["src/components/*"],
  "@navigation/*": ["src/navigation/*"],
  "@store/*":      ["src/navigation/store/*"],
  "@screens/*":    ["src/navigation/screens/*"],
  "@assets/*":     ["src/assets/*"],
  "@hooks/*":      ["src/hooks/*"],
  "@constants/*":  ["src/constants/*"]
}
```

---

## Redux DevTools

開發時按 `shift + m`，選擇 `redux-devtools-expo-dev-plugin`，即可在瀏覽器中查看：

- 所有 Redux Actions 歷史
- State 變化差異（diff）
- 時間旅行除錯

詳細說明請參閱 [docs/expo-redux-devtools.md](./docs/expo-redux-devtools.md)

---

## E2E 測試（Maestro）

### 測試流程概覽

```
e2e/mobile/
├── flows/
│   ├── smoke.yaml           # 完整 Smoke 測試（login + logout）
│   └── auth/
│       ├── login.yaml       # 登入流程
│       └── logout.yaml      # 登出流程
└── .env.example             # 環境變數範本
```

### 本地執行

1. 安裝 Maestro：

```bash
curl -Ls "https://get.maestro.mobile.dev" | bash
```

2. 建立 `.env` 並設定變數：

```bash
cp e2e/mobile/.env.example e2e/mobile/.env
```

```
APP_ID=com.yourcompany.yourapp
TEST_USERNAME=demo
TEST_PASSWORD=password
```

3. 啟動應用程式（iOS 模擬器或 Android 模擬器），然後執行：

```bash
maestro test e2e/mobile/flows/smoke.yaml \
  --env APP_ID=com.yourcompany.yourapp \
  --env TEST_USERNAME=demo \
  --env TEST_PASSWORD=password
```

### CI（GitHub Actions）

`.github/workflows/e2e-mobile.yml` 定義三個 Job：

| Job | Runner | 說明 |
|-----|--------|------|
| `setup` | ubuntu-latest | 檢查 `package.json` 是否存在，輸出 `has_package` |
| `e2e-android` | ubuntu-latest + KVM | EAS 建置 APK → 啟動 Android 模擬器 → Maestro |
| `e2e-ios` | macos-latest | EAS 建置 Simulator Build → 啟動 iOS 模擬器 → Maestro |

`setup` job 的輸出 `has_package` 控制 E2E jobs 是否執行，讓骨架 repo 本身（無 `package.json`）可以安全地跑 CI 而不會失敗。

**所需 GitHub Secrets / Variables：**

| 類型 | 名稱 | 說明 |
|------|------|------|
| Secret | `EXPO_TOKEN` | EAS 認證 token |
| Secret | `TEST_USERNAME` | E2E 測試帳號 |
| Secret | `TEST_PASSWORD` | E2E 測試密碼 |
| Variable | `ANDROID_APP_ID` | Android App ID（如 `com.yourcompany.app`） |
| Variable | `IOS_APP_ID` | iOS Bundle ID（如 `com.yourcompany.app`） |

### testID 規範

所有可互動元件都已加上 `testID`，供 Maestro 識別：

| testID | 位置 |
|--------|------|
| `go-to-login-button` | PublicScreen |
| `username-input` | LoginScreen |
| `password-input` | LoginScreen |
| `login-button` | LoginScreen |
| `login-error-message` | LoginScreen |
| `home-welcome-title` | HomeScreen |
| `logout-button` | HomeScreen |

---

## 安裝的套件

| 套件 | 說明 |
|------|------|
| `react-redux` | React Redux 綁定 |
| `redux` | Redux core |
| `redux-saga` | 副作用處理中介軟體 |
| `redux-persist` | 狀態持久化 |
| `redux-devtools-expo-dev-plugin` | Redux 除錯工具（Expo DevTools） |
| `@react-native-async-storage/async-storage` | redux-persist 儲存引擎 |
| `expo-secure-store` | 安全 token 儲存 |
| `expo-haptics` | 觸覺回饋 |
| `expo-web-browser` | 外部瀏覽器 |
| `expo-image` | 高效圖片元件 |
| `expo-linking` | Deep link 支援 |
| `yup` | Schema 驗證 |
| `color` | 顏色處理 |
| `react-native-modal` | Modal 元件（New Architecture 相容） |
| `react-native-config` | 環境變數管理 |

---

## 常見問題

**套件版本相容性警告**

```bash
npx expo install --fix
```

**Metro Bundler 快取問題**

```bash
npx expo start -c
```

**iOS 模擬器無法啟動**

```bash
xcode-select --install
```

---

## 相關資源

- [Expo SDK 53 文件](https://docs.expo.dev/)
- [EAS Build](https://docs.expo.dev/build/introduction/)
- [React Navigation](https://reactnavigation.org/docs/getting-started)
- [Redux](https://redux.js.org/introduction/getting-started)
- [Redux Saga](https://redux-saga.js.org/docs/introduction/GettingStarted)
- [redux-persist](https://github.com/rt2zz/redux-persist)
- [Maestro E2E](https://maestro.mobile.dev/)
- [expo-secure-store](https://docs.expo.dev/versions/latest/sdk/securestore/)
- [redux-devtools-expo-dev-plugin](https://github.com/expo/dev-plugins/tree/main/packages/redux-devtools)
