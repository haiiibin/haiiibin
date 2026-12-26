<a href="https://haiiibin.github.io/"><img src="./images/harbour/island.svg" width="100%" alt="Allen Yu · Data &amp; AI Analyst. Visit Harbour Island, my interactive portfolio."></a>

**Data & AI Analyst · UBC MBAN**<br>I build open-source tools to check data, research investments and edit video.

[Portfolio](https://haiiibin.github.io/) · [Business tools](https://haiiibin.github.io/tools/) · [Interactive lab](https://haiiibin.github.io/lab/) · [Writing](https://haiiibin.github.io/#writing) · [Field guide](https://haiiibin.github.io/#field-notes/list) · [LinkedIn](https://www.linkedin.com/in/haiiibin) · [Email](mailto:haibiny123@gmail.com)

> **[EdgarTools #2218](https://github.com/dgunning/edgartools/pull/2218) · Merged**<br>I added an MCP tool to reconcile 10-K revenue. [Trace the $5.48B gap in Optum’s filing](https://haiiibin.github.io/writing/optum-revenue/). The maintainer [tested it on 18 companies](https://github.com/dgunning/edgartools/pull/2218#pullrequestreview-6502623749).

## Selected projects

**[data-profiler-mcp](https://github.com/haiiibin/data-profiler-mcp)** · Why is the sales total C$305 too high?

<a href="https://haiiibin.github.io/writing/sales-cleanup/"><img src="./images/showcase/receipt.svg" width="100%" alt="Sales sample. A repeated C$305 order raised the total from C$3,218.74 to C$3,523.74."></a>

The profiler flagged a duplicate. Lines 16 and 17 of the [sample CSV](https://github.com/haiiibin/data-profiler-mcp/blob/5fac54456cd1e8593cf541e3ab4acfef4921dd4b/examples/sample.csv) both list order `1015`. [Try both fixes](https://haiiibin.github.io/writing/sales-cleanup/) · [Check your own CSV or Excel file locally →](https://haiiibin.github.io/tools/csv-health-check/)

<details>
<summary>How did the profiler catch it? (Demo)</summary>

The profiler compares every column. Both rows match exactly, so counting the order once brings the sample total to C$3,218.74.

[Read the duplicate check](https://github.com/haiiibin/data-profiler-mcp/blob/5fac54456cd1e8593cf541e3ab4acfef4921dd4b/src/data_profiler_mcp/profiling.py#L374-L402) · [Install from PyPI](https://pypi.org/project/data-profiler-mcp/)

<a href="https://github.com/haiiibin/data-profiler-mcp/blob/main/docs/demo.gif"><img src="https://raw.githubusercontent.com/haiiibin/data-profiler-mcp/main/docs/demo.gif" width="700" alt="Data Profiler MCP demo"/></a>

</details>

<p align="center">
  <a href="https://github.com/haiiibin/claude-multi-agent-investing"><img src="./images/showcase/research.svg" width="260" alt="claude-multi-agent-investing. Three views of a stock plus bull and bear cases."></a>
  <a href="https://github.com/haiiibin/acb-tax-mcp"><img src="./images/showcase/tax.svg" width="260" alt="acb-tax-mcp. Flags a C$239.90 loss in the sample trades."></a>
  <a href="https://github.com/haiiibin/vlog-pipeline"><img src="./images/showcase/vlog.svg" width="260" alt="vlog-pipeline. 37s of simulated clips in a 25s timeline with titles."></a>
</p>

<details>
<summary>What if all three reviewers are neutral?</summary>

**[Claude Multi-Agent Investing](https://github.com/haiiibin/claude-multi-agent-investing)**

The `/research` workflow records a pass. It asks each reviewer for the price or metric that would change their view. Bull and Bear argue each side separately. The tool never places trades.

[Try the voting rules](https://haiiibin.github.io/lab/#agents) · [Read the decision rules](https://github.com/haiiibin/claude-multi-agent-investing/blob/c53854705dba03989d6bea0b702f2262c7ca0b75/.claude/commands/research.md?plain=1#L30-L65)

</details>

<details>
<summary>Why was the C$239.90 loss flagged?</summary>

**[ACB Tax MCP](https://github.com/haiiibin/acb-tax-mcp)**

In the [sample trades](https://github.com/haiiibin/acb-tax-mcp/blob/3408d1225505f76e0925b0a2fd689369d1a92a3b/examples/sample_trades.csv), the investor sells 40 BNS shares at a loss on April 10 and buys back 40 on April 25. The tool flags the full C$239.90 as a potential superficial loss.

[Explore average cost](https://haiiibin.github.io/lab/#cost) · [Check the calculation](https://github.com/haiiibin/acb-tax-mcp/blob/3408d1225505f76e0925b0a2fd689369d1a92a3b/src/acb_tax_mcp/acb.py#L82-L185) · [Install from PyPI](https://pypi.org/project/acb-tax-mcp/)

<a href="https://github.com/haiiibin/acb-tax-mcp/blob/main/docs/demo.gif"><img src="https://raw.githubusercontent.com/haiiibin/acb-tax-mcp/main/docs/demo.gif" width="700" alt="ACB Tax MCP demo"/></a>

</details>

<details>
<summary>How did 37 seconds of clips become 25?</summary>

**[Vlog Pipeline](https://github.com/haiiibin/vlog-pipeline)**

I tested the simple composer with simulated clips of 12, 5 and 20 seconds. It kept up to 8 seconds per clip and added two title cards.

`2.5s intro + 8s + 5s + 8s + 1.5s outro = 25s`

[Try the storyboard](https://haiiibin.github.io/lab/#cut) · [Read the timeline builder](https://github.com/haiiibin/vlog-pipeline/blob/f37c46297122858ad10fb95b1ade8cd3a8b059ad/src/compose.py#L12-L41)

</details>

## Other merged contributions

- [Darts #3167](https://github.com/unit8co/darts/pull/3167) · Made the minimum training length configurable for short time series.
- [PuLP #936](https://github.com/coin-or/pulp/pull/936) · Exposed the CBC solver’s random seed for reproducible optimization.
- [yahoo-finance-mcp #17](https://github.com/Alex2Yang97/yahoo-finance-mcp/pull/17) · Normalized US share-class tickers such as `BRK.B`.

## Background

**University of British Columbia** · Master of Business Analytics, 2025 · BA in Economics, Minor in Commerce, with distinction, 2024

**Methods** · Forecasting, mathematical optimization, statistical inference and machine learning · [How I work](https://haiiibin.github.io/#how-i-work)

**Tools** · pandas, scikit-learn, Gurobi, Power BI, Tableau, MCP, Codex and Claude Code · [Interactive skills radar](https://haiiibin.github.io/#skills)

<img src="https://skillicons.dev/icons?i=python,r,mysql,postgres,mongodb,sklearn,pytorch,tensorflow,aws,gcp,azure,git&amp;perline=12" alt="Python, R, MySQL, PostgreSQL, MongoDB, scikit-learn, PyTorch, TensorFlow, AWS, Google Cloud, Azure and Git" width="520"/>

<details>
<summary>Harbour Island · Meet the six companions</summary>

<img src="./images/harbour/shell.png" width="18" alt=""> Follow the trails and collect shells to see how each companion evolves.

<a href="https://haiiibin.github.io/#field-notes/evolution"><img src="./images/harbour/guide.svg" width="100%" alt="Day companions Budskip, Pipbee and Puffpeak and night companions Moondrift, Lumibell and Duskquill, each with their evolved form."></a>

[Visit by day](https://haiiibin.github.io/#field-notes/day) · [Visit at night](https://haiiibin.github.io/#field-notes/night) · [Open the evolution guide](https://haiiibin.github.io/#field-notes/evolution)

</details>
