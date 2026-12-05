# 托管连通性测试（GitHub Pages）

一个**单文件、零外部请求**的静态页，用来验证：

1. 你的手机网络能不能打开 GitHub Pages，耗时多少
2. 反复打开是否稳定（会不会偶发超时）
3. GitHub Actions 定时部署是否生效（页面上的构建时间会变）

> 这不是最终日报，只是技术验证。

## 方式一：手动部署（约 2 分钟，不用给任何人 token）

1. 在 GitHub 新建仓库：`daily-brief-test`，选 **Public**（私有仓库用 Pages 需要付费版）。
2. 上传两个文件，保持目录结构：

   ```
   index.html
   .github/workflows/pages.yml
   ```

   网页上传时把 `pages-test` 文件夹整个拖进去即可（或在仓库里用 “Add file → Upload files”）。

3. 打开仓库 **Settings → Pages**，把 **Source** 改成 **GitHub Actions**。
4. 打开 **Actions** 标签，选 `pages-connectivity-test`，点 **Run workflow**。
5. 等 1–2 分钟，页面地址在 Actions 的 deploy 步骤里，形如：

   ```
   https://<你的用户名>.github.io/daily-brief-test/
   ```

6. 把这个地址发我，我用你这台手机的网络连续测 24 小时（每 10 分钟一次），给出可用率与耗时分布。

## 方式二：给一个临时 token，我全自动做

- 新建 **fine-grained token**：只选 `daily-brief-test` 这一个仓库，
  权限只要 **Contents: Read and write** + **Pages: Read and write**。
- 有效期设 1 天，用完在 Settings → Developer settings 里撤销。
- 我会建库、推文件、开 Pages、触发部署，并把 URL 和 24 小时监测结果一起给你。

> 不要把 token 写进仓库文件里，只在对话中给一次。

## 怎么判断“能正常运行”

- 页面能打开，且顶部构建时间在 30 分钟内 → 部署链路通
- 连续 24 小时监测可用率 ≥ 95%、P90 耗时 < 3s → 可以继续用 Pages
- 达不到 → 把 `index.html` 原样挪到腾讯云 CloudBase 静态托管（国内实测 430ms），代码不用改

## 注意

- 测试期每 30 分钟构建一次，验证完记得把 `schedule` 删掉，改成每天一次。
- 仓库里不要放任何 token、cookie、API key。
