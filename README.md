# OpenFlux Hub Extension Registry

> **OpenFlux Hub** 官方扩展仓库索引与分发清单（Extension SDK v1）

## 定位与职责

- 维护官方已验签的扩展索引 `registry.json`，供主程序「扩展仓库」按需拉取。
- 所有 `.afext` 扩展包均经由 **6 项 `verify-ext` 安全门禁** 校验，并使用 **Ed25519 + SHA-256** 签名发布。
- **分发策略**：大体积 `.afext` 扩展包通过 GitHub Releases 与 **腾讯云 CNB（`cnb.cool`）** 国内镜像分发，不直接提交至 Git 仓库历史；轻量 JSON 索引清单可通过独立轻量服务器缓存加速。

## 收录扩展

| ID | 类型 | 说明 | 仓库 |
| :--- | :--- | :--- | :--- |
| `sparklink-keyboard` | 设备扩展 | 星闪悦动方案磁轴键盘驱动 | [ext-sparklink-keyboard](https://github.com/OpenFlux-Hub/ext-sparklink-keyboard) |
| `mchose-keyboard` | 设备扩展 | MCHOSE 迈从键盘系列驱动 | [ext-mchose-keyboard](https://github.com/OpenFlux-Hub/ext-mchose-keyboard) |
| `mchose-mouse` | 设备扩展 | MCHOSE 迈从无线鼠标与磁吸座驱动 | [ext-mchose-mouse](https://github.com/OpenFlux-Hub/ext-mchose-mouse) |
| `feat-auto-switch` | 功能扩展 | 跨品牌跟随软件自动切换板载配置 | [feat-auto-switch](https://github.com/OpenFlux-Hub/feat-auto-switch) |
| `feat-gif-lighting` | 功能扩展 | 跨品牌 GIF / 图像实时灯效推流 | [feat-gif-lighting](https://github.com/OpenFlux-Hub/feat-gif-lighting) |
| `feat-rgb-sync` | 功能扩展 | 多品牌神光同步无限画布与音频律动 | [feat-rgb-sync](https://github.com/OpenFlux-Hub/feat-rgb-sync) |

## 当前状态

> 仓库已完成初始化，待扩展包与签名清单统一验收后正式发布。

## 相关链接

- 主程序底座：[OpenFlux-Hub/openflux-hub](https://github.com/OpenFlux-Hub/openflux-hub)
- 开源协议：MIT License
