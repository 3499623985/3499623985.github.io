# App Support & Privacy Pages

各应用的公开支持页与隐私政策静态托管仓库（GitHub Pages）。

## 目录规范

每个应用在 `app/` 下建立独立目录（全小写、短横线分隔），统一使用固定文件名：

```text
app/
└── <app-slug>/
    ├── support.html
    └── privacy.html
```

对应访问链接：
- 支持页：`https://3499623985.github.io/app/<app-slug>/support.html`
- 隐私政策：`https://3499623985.github.io/app/<app-slug>/privacy.html`

## 已发布应用

| 应用 | 支持页 | 隐私政策 |
| --- | --- | --- |
| Wordtide | https://3499623985.github.io/app/wordtide/support.html | https://3499623985.github.io/app/wordtide/privacy.html |
| Spellshore | https://3499623985.github.io/app/spellshore/support.html | https://3499623985.github.io/app/spellshore/privacy.html |
| Sudoku Trail | https://3499623985.github.io/app/sudoku-trail/support.html | https://3499623985.github.io/app/sudoku-trail/privacy.html |

## 日常维护

1. 新增应用：在 `app/<app-slug>/` 下放入 `support.html` 和 `privacy.html`，提交到 `main` 分支（或提 PR 合并）。
2. 修改页面：直接编辑对应目录的 HTML 文件并提交，GitHub Pages 约 1 分钟自动生效。
3. **不要删除或重命名已上架应用的目录与文件**，避免已发布版本内的链接 404。
