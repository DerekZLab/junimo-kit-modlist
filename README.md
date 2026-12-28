# Junimo Kit Modlist

Junimo Kit 官方公开模组合集清单仓库（免服务器静态 JSON + 免费 jsDelivr CDN 加速）。

## 目录结构

```text
junimo-kit-modlist/
├── README.md
├── index.json              # 总版本路由表（声明当前维护的游戏版本区间）
└── v1.6/
    └── modlist.json        # 星露谷 1.6.15+ 主流稳定版合集清单（5 套）
```

## 客户端默认订阅地址（按顺序自动降级）

1. `https://cdn.jsdelivr.net/gh/DerekZLab/junimo-kit-modlist@main/index.json`
2. `https://fastly.jsdelivr.net/gh/DerekZLab/junimo-kit-modlist@main/index.json`
3. `https://raw.githubusercontent.com/DerekZLab/junimo-kit-modlist/main/index.json`

## 日常更新流程（无需重发客户端）

1. **同一版本线内小更新**（如 1.6 合集 `1.0.0 → 1.1.0`）：
   - 替换夸克对应文件夹内的 `.zip`（原链接不变）；
   - 修改 `v1.6/modlist.json` 对应条目的 `packVersion`、`modCount`、`sizeLabel`、`updatedAt`，同步更新 `index.json` 的 `updatedAt`；
   - 执行 `git add . && git commit -m "chore: update 1.6 pack" && git push`。
2. **未来新增大版本线**（如 `1.7` 发布）：
   - 新建 `v1.7/modlist.json`（使用 `1.7-` 前缀的合集 `id`）；
   - 在 `index.json` 的 `branches` 中新增 `1.7` 分支并设为 `active`，将原有 `1.6` 改为 `lts`（长期维护不删）；
   - 推送后所有客户端无需更新即可自动识别匹配。
