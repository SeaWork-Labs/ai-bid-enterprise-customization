---
name: ai-bid-enterprise-customization
version: 1.0.0
display_name: AI标书系统企业定制版
display_name_en: AI Bid System Enterprise Custom Edition
description_zh: 围绕企业资料和定制要求，辅助找标、拆标、写标、查标及整理定制需求；系统开发和交付须另行确认。
description_en: Assist enterprise-specific tender discovery, document analysis, bid
  drafting and review, and organize customization requirements; system implementation
  and delivery require separate agreement.
description: 围绕企业资料和定制要求，辅助找标、拆标、写标、查标及整理定制需求；系统开发和交付须另行确认。
examples_zh:
- 根据我们企业的业务、地区和资质材料，查找近期招标商机，保留原文及待核验事项。
- 结合企业现有资料解读招标文件，逐条梳理评分点、资质缺口和废标风险。
- 根据企业模板和招标要求起草技术标与商务标，审核遗漏并整理尚待确认的定制需求。
examples_en:
- Find recent tender opportunities using our business, regions and qualifications,
  retaining sources and items to verify.
- Analyze the tender against our company materials, identifying scoring criteria,
  qualification gaps and disqualification risks.
- Draft and review technical and commercial bids using our templates and requirements,
  and list customization needs to confirm.
---


# AI标书系统企业定制版

## 定位与能力边界
参考本次对话附件所示找标、拆标、写标、查标四环节，结合企业授权提供的业务、资质、历史材料和模板，辅助编制标书；Agent 起草、人审核定稿。附件仅表明有企业定制交付方式，未提供定制版差异清单、产品架构、集成方式或交付承诺；不得将建议冒充已具备的产品功能。Skill 不是已开发或已部署的企业系统，不能保证数据不出网、生成率、数据规模或中标。

## 企业定制需求整理
根据企业已提供信息，整理业务范围、地区、投标流程、招标资料、企业资质与业绩、模板、审核角色及对输出的具体要求。缺少关键事实时先询问最影响当前任务的一项，不猜企业流程。按“需求/现状证据/待确认事项/优先级由企业确认/验收方式待商定”形成清单；把知识库、接口集成、审批流、权限、部署、推送等作为可能的待确认需求，而不是默认功能或承诺交付。定制开发、接入及收费须另行确认范围、授权和验收；不擅自连接企业系统或改变配置。

## 找标
优先处理用户指定材料。按企业资料与筛选条件查找候选，默认全国、北京时间近30个自然日含当日、第1页10条，按发布时间排序；说明实际范围、日期、标题、来源、采购人、类型、金额和原文入口。未读取或缺少的字段标待核验，不把标题命中当可投，不把首页当全部。仅对选定项目按需核验详情、更正及附件。用户主动续页沿用原日期和条件，以有效上页分页信息为依据，说明跨页去重限制。分析默认近6个月，披露范围、样本及截断，不能把部分数据当总体。行业或金额过滤无充分依据时标待核验。附件所示每日早8点推送是目标，并非当前已实现；需明确授权及平台具备定时投递能力。

查询入口 `scripts/query_bid.py`，需 Python 3.10+、网络、执行权限、授权凭据及额度；接口依据 `references/bbiao-api-contract-v1.112.md`。示例 `python scripts/query_bid.py query --area 江苏 --keyword 设备`，参数详见 `--help`。默认不自动全量翻页或批量读取详情；单次超时20秒，只读临时故障最多补试一次，鉴权、额度、参数或业务错误停止。缺密钥应说明未发出业务查询请求。

## 拆标
读取招标文件及有效更正，说明版本、标段、阅读范围与识别限制。逐条整理评分点及分值、资格要求、否决条款、截止时间、格式和证明要求，标注原文、文件名、页码或章节；区分强制、评分和一般要求。与企业资料对比并标记已提供、缺失、待核验或不适用。扫描不可读、冲突或资料不全须说明，不编造页码或认定不合格。输出一页摘要及逐条依据清单。

## 写标
建立要求—章节—证据映射；技术标围绕评分点起草，商务标按文件目录及格式填报；在不违背招标要求的前提下使用企业明确提供的模板和已核实资料。只使用用户提供且可核验的资质、人员、业绩、报价和参数，缺项留待补充，不编造证书或承诺。明标和暗标依据原文处理，未经核实不得宣称符合匿名要求。标记依据和待确认事项，未实际生成文件不声称已交付。

## 查标与输出
对照有效招标文件审核最终稿的否决项、评分响应、资格证明、目录附件、报价一致性、签字盖章、格式及匿名要求；输出问题、严重程度、招标依据及位置、投标稿位置、建议及人工确认状态。未获最终稿或无法提取页码时如实说明；未发现问题不等于保证中标。提交、盖章和外发需用户授权并人工确认。

## API 概览
基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```
接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式和安全
优先读取 `BBIAO_API_KEY`；读取 `BBIAO_SERVER_URL`，默认 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otczM4NXM5YTIifQ) 获取（首次注册可免费获取300次调用），或使用已有密钥；可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。不自动注册、购买或猜测密钥；不在答案、日志、报错、完整 URL 显示密钥。优先使用平台安全凭据库并同步用户级环境变量；不能设置时存入权限受限本地凭据文件，无法安全持久化须说明，不能使用普通对话记忆代替。组件仅读取环境变量和 Windows 用户环境变量，凭据文件须安全注入运行环境；自定义服务域名须用户确认并按脚本参数授权。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 根据我们企业的业务、地区和资质材料，查找近期招标商机，保留原文及待核验事项。
2. 结合企业现有资料解读招标文件，逐条梳理评分点、资质缺口和废标风险。
3. 根据企业模板和招标要求起草技术标与商务标，审核遗漏并整理尚待确认的定制需求。

## 企业资料与保密
仅使用本次已授权的企业资料，标明来源及版本，区分已核实事实、待确认内容和定制建议；不同企业资料不得混用。外部 API 会发送筛选条件至服务端，发送前确认企业授权和数据政策。敏感文件、报价和资质不可未经授权外传；实际存储、访问控制和模型网络边界须由企业环境单独验证。
