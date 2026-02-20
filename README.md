# MatchMuse – 法律页面与发布用 URL

本目录包含 Google Play 发布时需要的 **隐私政策** 和 **服务条款** 页面（HTML），可通过 **GitHub Pages** 得到可公开访问的 URL，填到 Play Console。

---

## 文件说明

| 文件 | 用途 |
|------|------|
| `privacy-policy.html` | 隐私政策（Play 必填） |
| `terms-of-service.html` | 服务条款（建议填写） |

发布前请把两页中的 **`[Your support email]`** 替换成你的真实支持邮箱。

---

## 如何得到「git 可访问」的 URL（GitHub Pages）

### 1. 把仓库推到 GitHub

- 在 GitHub 新建仓库（如 `googleplayphoto` 或 `matchmuse`），把本地项目 push 上去。

### 2. 开启 GitHub Pages

- 打开仓库 → **Settings** → 左侧 **Pages**。
- **Source** 选 **Deploy from a branch**。
- **Branch** 选 `main`（或你的默认分支），**Folder** 选 **/docs**。
- 点 **Save**。等一两分钟后会显示：  
  `Your site is live at https://<你的用户名>.github.io/<仓库名>/`

### 3. 最终 URL 示例

若用户名为 `jane`，仓库名为 `googleplayphoto`：

- 隐私政策：  
  **https://jane.github.io/googleplayphoto/privacy-policy.html**
- 服务条款：  
  **https://jane.github.io/googleplayphoto/terms-of-service.html**

把上述链接复制到 Google Play Console 对应位置即可。

---

## 在 Play Console 里填哪里

1. 打开 [Google Play Console](https://play.google.com/console) → 选择应用 **MatchMuse**。
2. **政策** → **应用内容**：
   - 找到 **隐私政策** → 点「开始」或「修改」→ 填 **隐私政策 URL**（即上面的 `privacy-policy.html` 链接）。
3. 若要求提供 **服务条款** 或 **条款与条件**，填 `terms-of-service.html` 的链接。
4. 其他必填项（如数据安全、广告声明等）按 Play 引导在控制台内逐项填写即可。

---

## 不用 GitHub 时

若使用 GitLab、Gitea 等：

- **GitLab**：仓库 → **Deploy** → **Pages**，把 `docs` 设为发布目录，得到类似 `https://<用户名>.gitlab.io/<仓库名>/`，后接 `privacy-policy.html`。
- 也可把 `docs` 里的 HTML 上传到任意可公网访问的网站或静态托管（如 Firebase Hosting、Netlify），用得到的 URL 填到 Play。
