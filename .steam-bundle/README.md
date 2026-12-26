# .steam-bundle — vendor.cjs 的复现环境

`steam/vendor.cjs` 是用 esbuild 把 `steam/connector.mjs` 和它的依赖打成的单文件。
这个目录把复现它所需的一切钉死：依赖版本在 `package-lock.json` 里，构建参数在 `build.mjs` 里。

## 复现步骤

```bash
cd .steam-bundle
npm ci
cd ..
node .steam-bundle/build.mjs            # 缺省指向本仓库根（模组目录本身）
# 或：node .steam-bundle/build.mjs <别的模组目录>
```

产物：`<模组目录>/steam/vendor.cjs`，同时刷新 `system.pem` 与 `deps/lzma`。

## 版本

| 组件 | 版本 |
| --- | --- |
| Node.js（构建时使用） | v22.22.2 |
| esbuild | 0.28.2（`--target=node18 --platform=node --format=cjs`，参数在 `build.mjs`） |
| steam-user | 5.3.0 |
| lzma（运行时包，进 `steam/deps/lzma`） | 2.3.2 |
| 其余依赖 | 见 `package-lock.json`，全部精确钉死 |

仓库里现行的 `steam/vendor.cjs`：8,284,751 B，sha256
`6e99e810957b27c5827298014d27119823b599c93494e9edd3cf0757b2ffde12`。
用这里钉死的依赖与参数重新构建后，请核对它的 sha256 与这行一致（「逐字节一致」是最初
v1.3.1 快照时在本机两次独立 `npm ci` + 构建上验证过的性质；换目录名时仅差 esbuild 给入口
文件写的那一行模块路径注释，路径跟着构建时的目录变）。

有一个限制要说清楚：esbuild 给**入口文件**写的模块注释是相对构建工作目录的路径
（含目标目录/工作目录名），换了目录只差这一行注释（字节数不变）；仓库路径本身（检出的
盘符、上层目录）不影响产物其余部分。

## 两个刻意的决定

- `.npmrc` 写了 `legacy-peer-deps=true`：`steam-user` 声明了 peerDependency `lzma-native`
  （原生模块），我们故意不装它 —— 运行时 `requireWithFallback("lzma-native", "lzma")` 会退到
  纯 JS 的 `lzma`，后者以精确版本列在 `dependencies` 里，由 `build.mjs` 整包复制到
  `steam/deps/lzma`。
- 运行时包目录叫 `deps/` 而不是 `node_modules/`：folium-compound 收录模组时会跳过任何一层叫
  `node_modules` 的目录，签名后的包里就没了，`require` 产物那一步直接失败。
  `build.mjs` 会把产物里的 `requireWithFallback("lzma-native", "lzma")` 改写成指向
  `./deps/lzma` 的相对路径。

## 第三方许可证

`steam/THIRD-PARTY-NOTICES.md` 的「产物中的版本」一列与这里的 lock 一一对应。
