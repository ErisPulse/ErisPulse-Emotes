# ErisPulse-Emotes 开发事项

你必须遵守以下规则：

## 协议与兼容
- 1. 官方表情包资源仓（CC BY-NC 4.0）：emotes.json 为表情包元信息、分类与表情清单，emotes.schema.json 为结构契约，gifs/ 为资源本体
- 2. emotes.json 必须通过 schema 校验：必填字段（name/by/license/count/width/height/format/categories/emotes）不缺，count 等于 emotes 长度，license 为 SPDX 标识
- 3. 已发布的表情文件名与分类键不得改名或删除（下游按名引用）；新增走追加
- 4. 资源须有明确来源与授权；第三方素材需授权证明，非商用许可不得变更

## 代码与测试
- 5. 索引变更离线跑 JSON schema 校验；新增资源校验文件完整性、尺寸与格式
- 6. 资源文件名不含空格与特殊字符；仓库无构建步骤，推 main 即生效（下游经 raw 消费）

## 文档与发布
- 7. README 分语言（英 README.md + 中 README.zh-CN.md + 繁中/日/俄），简洁事实式，许可与署名标注清晰
- 8. 用户可感知变更记录净差异；无 PyPI 发布流程

## 提交信息
- 9. 一行主题：Conventional Commits 类型前缀 + 中文概述；禁括号副标题、禁过程状态注记
