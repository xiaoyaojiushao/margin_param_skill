---
name: margin-param-skill
description: Use when the user asks about A-share margin financing or securities lending parameters, peer broker comparisons, financing margin ratio, securities lending margin ratio, collateral discount or haircut, pledge ratio, concentration group, or whether an internal margin parameter is aggressive or conservative versus peer brokers. The skill guides the agent to call the margin_param MCP server tools instead of guessing specific broker parameter values.
---

# margin-param-skill

## Purpose

Use this skill when the user asks about margin financing or securities lending parameters for A-share stocks, especially when comparing parameters across peer brokers.

The available MCP server is `margin_param`, which provides tools to query margin-related parameters from supported brokers, including financing margin ratio, securities lending margin ratio, collateral discount or haircut, pledge ratio, and concentration group.

## When to use this skill

Use the `margin_param` MCP tools when the user asks to:

- Query margin parameters for a specific A-share stock.
- Compare margin parameters across multiple brokers.
- Query one broker's parameters for a given stock.
- Identify whether a broker's setting is more aggressive or conservative than peers.
- Support internal parameter-setting recommendations with peer data.
- Check financing margin ratio, securities lending margin ratio, collateral discount ratio, guarantee ratio, haircut, or concentration group.

Typical user phrases include:

- 查一下这只股票的两融参数
- 同业参数是多少
- 各家券商融资保证金比例
- 担保物折算率
- 融券保证金比例
- 集中度分组
- 我们这个参数和同业比激进还是保守
- 帮我给一个按率建议

## Supported market and code format

The MCP server supports A-share stock codes in the following formats:

- Shanghai Stock Exchange: `600519.SH`
- Shenzhen Stock Exchange: `000001.SZ`
- Beijing Stock Exchange: `920002.BJ`

If the user provides a 6-digit stock code without suffix, infer the market only when obvious:

- Codes starting with `6` usually use `.SH`.
- Codes starting with `0` or `3` usually use `.SZ`.
- Codes starting with `8` or `9` may use `.BJ`.

If the market cannot be confidently inferred, ask the user to confirm.

## Tool selection rules

### Use `query_margin_params`

Use this tool when the user wants to compare one stock across multiple brokers.

Examples:

- 查一下 `000001.SZ` 各家券商的两融参数
- `600519.SH` 同业融资保证金比例是多少
- `920002.BJ` 在 8 家券商里的担保折算率对比

Default behavior:

- Query all supported brokers unless the user asks to exclude some brokers.
- If the user specifies a date, pass it as `date`.
- If the user says 今天 or does not specify date, leave `date` blank.
- If the user asks to exclude brokers, pass those brokers in `exclude`.

### Use `query_single_broker`

Use this tool when the user asks about one specific broker.

Examples:

- 中信证券对 `000001.SZ` 的参数是多少
- 招商证券的 `600519.SH` 担保折算率是多少

Required fields:

- `stock_code`
- `broker`

Optional field:

- `date`

### Use `list_supported_brokers`

Use this tool when:

- The user asks which brokers are supported.
- The user mentions a broker that may not be supported.
- You need to clarify available broker names.

## Answering style after tool use

After receiving MCP results, summarize in business language, not just raw JSON.

For cross-broker comparisons, provide:

1. Overall conclusion.
2. Broker-level parameter table.
3. Highest, lowest, and middle-range comparison when available.
4. Whether the user's current parameter appears aggressive, neutral, or conservative if the user provides their current setting.
5. Cautions if data is missing, stale, or inconsistent.

Do not invent missing broker data. If a broker has no result, clearly say it is missing.

## Important constraints

- Do not use this MCP for general market data, prices, fundamentals, financial statements, or news.
- Do not use this MCP for regulatory interpretation unless the user explicitly asks for peer parameter data.
- Do not fabricate margin parameters. Always call the MCP when specific broker parameters are requested.
- If the user asks for a recommendation, first query peer parameters, then explain that the recommendation is based on peer comparison plus risk judgment.