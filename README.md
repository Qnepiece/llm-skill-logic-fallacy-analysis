# llm-skill-logic-fallacy-analysis
LLM 技能：全文逻辑谬误分析 + 社科翻译偏差校正，支持豆包/ChatGPT/Claude


# LLM 技能：全文逻辑谬误分析 + 社科翻译偏差校正

## 功能简介
一套专为社科领域设计的 LLM（大模型）技能，包含两大核心能力：
1. 全文逻辑谬误分析：逐句识别文本中的所有逻辑谬误，标注类型+原文+错误原因；
2. 社科翻译偏差校正：校正因早期翻译导致的社科词汇（如自由主义、民主、个人主义）中文固有印象与西方原语境的偏差。

适配平台：豆包、ChatGPT、Claude、文心一言等所有支持自定义提示词的大模型。

## 快速使用
### 1. 逻辑谬误分析（独立版）
复制 `prompts/logic-fallacy-analysis.md` 中的 Prompt，设置为大模型的「系统提示词」，粘贴需要分析的文本即可。

### 2. 社科翻译偏差校正
复制 `prompts/social-science-translation-correction.md` 中的 Prompt，设置为系统提示词后提问/粘贴文本。

## 文件说明
- `prompts/`：存放所有核心 Prompt 文件，可直接复制使用；
- `vocab/`：社科翻译偏差词汇库（Markdown/Excel 版）；
- `examples/`：使用示例，包含输入文本和 AI 输出结果。

## 使用示例
见 `examples/` 目录，可直接参考。

## 许可证
本项目基于 MIT 协议开源，你可以自由使用、修改、分发。
