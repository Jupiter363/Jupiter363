<div align="center">

# Hi, I'm Jupiter

&emsp;&emsp;Graduate student at The Chinese University of Hong Kong and backend development engineer, researching AI applications and agent harness engineering with a focus on production-grade LLM systems. Open-source contributor across Spring AI Alibaba, Hermes Agent, and AI infrastructure, including an upstream P0 reliability fix for Hermes Agent's MCP gateway.

</div>

<h2 align="center">Tech Stack</h2>

<div align="center">

![Java](https://img.shields.io/badge/Java-9A6700?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-0969DA?style=flat-square&logo=python&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-8250DF?style=flat-square&logo=spring&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1F883D?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-0A3069?style=flat-square)
![Agent Engineering](https://img.shields.io/badge/Agent_Engineering-8250DF?style=flat-square)
![Vue](https://img.shields.io/badge/Vue-0969DA?style=flat-square&logo=vuedotjs&logoColor=white)

</div>

<h2 align="center">Open Source Focus Areas</h2>

<div align="center">

![MCP](https://img.shields.io/badge/MCP-CF222E?style=flat-square)
![LiteLLM](https://img.shields.io/badge/LiteLLM-0A3069?style=flat-square)
![Hermes Agent](https://img.shields.io/badge/Hermes_Agent-CF222E?style=flat-square)
![LLM Gateway](https://img.shields.io/badge/LLM_Gateway-1F883D?style=flat-square)
![Agent Frameworks](https://img.shields.io/badge/Agent_Frameworks-0969DA?style=flat-square)
![Agent Runtime](https://img.shields.io/badge/Agent_Runtime-8250DF?style=flat-square)
![Spring AI Ecosystem](https://img.shields.io/badge/Spring_AI_Ecosystem-9A6700?style=flat-square)

</div>

<h2 align="center">Open Source Contribution Dashboard</h2>

<div align="center">

As of December 3, 2026, I have opened <b>30 public pull requests across 9 upstream repositories</b>. Maintainers merged 7 directly and adopted the work from 4 others. <a href="https://www.jupiter-ws.cn/posts/open-source/open-source-contributions/">Engineering write-ups on my blog (中文)</a>

<table>
  <tr>
    <th>Metric</th>
    <th>Count</th>
    <th>Outcome</th>
  </tr>
  <tr>
    <td><a href="https://github.com/search?q=is%3Apr+is%3Apublic+author%3AJupiter363+-user%3AJupiter363+is%3Amerged&amp;type=pullrequests">Directly merged PRs</a></td>
    <td align="center"><b>7</b></td>
    <td>Maintainers merged the PR I opened.</td>
  </tr>
  <tr>
    <td><a href="#representative-work">Maintainer adoptions</a></td>
    <td align="center"><b>4</b></td>
    <td>Maintainers credited my patch or design and landed it separately.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/search?q=is%3Apr+is%3Apublic+author%3AJupiter363+-user%3AJupiter363+is%3Aopen&amp;type=pullrequests">Open PRs</a></td>
    <td align="center"><b>10</b></td>
    <td>9 open for review and 1 draft.</td>
  </tr>
  <tr>
    <td>Other closed PRs</td>
    <td align="center"><b>9</b></td>
    <td>Includes superseded proposals and problems fixed independently upstream.</td>
  </tr>
  <tr>
    <td><a href="https://github.com/search?q=is%3Aissue+is%3Apublic+author%3AJupiter363+-user%3AJupiter363&amp;type=issues">Upstream issues I filed</a></td>
    <td align="center"><b>8</b></td>
    <td>4 completed and 4 open.</td>
  </tr>
</table>

</div>

<h2 align="center">Representative Work</h2>

<div align="center">

A compact map of my own projects and large open-source ecosystems I have contributed to.

<table>
  <tr>
    <th>Work</th>
    <th>Why it matters</th>
    <th>Evidence</th>
  </tr>
  <tr>
    <td><b>Hermes Agent · Session import validation</b></td>
    <td>I reported a P2 bug that could leave imported sessions unreadable. The maintainer credited my validation design, including checks on decoded values and SQLite integer bounds, and reimplemented it on main. The fix shipped in v0.21.6.</td>
    <td><a href="https://github.com/NousResearch/hermes-agent/issues/63954">P2 report</a> · <a href="https://github.com/NousResearch/hermes-agent/pull/63956#issuecomment-6020638400">Design credit</a> · <a href="https://github.com/NousResearch/hermes-agent/pull/134007">Merged PR</a> · <a href="https://github.com/NousResearch/hermes-agent/releases/tag/v0.21.6">Release</a></td>
  </tr>
  <tr>
    <td><b>LiteLLM · MCP tool pagination</b></td>
    <td>Agents could see only the first page of an upstream server’s tools. My patch followed pagination cursors. A maintainer credited and rebased it, added safeguards, and shipped the fix in v1.101.0.</td>
    <td><a href="https://github.com/BerriAI/litellm/pull/32244#issuecomment-5500749490">Patch credit</a> · <a href="https://github.com/BerriAI/litellm/pull/39172">Merged PR</a> · <a href="https://github.com/BerriAI/litellm/releases/tag/v1.101.0">Release</a></td>
  </tr>
  <tr>
    <td><b>AgentScope · Reply recovery</b></td>
    <td>My PR emits a terminal event when an agent reply fails and maps it to AG-UI’s <code>RUN_ERROR</code> so the WebUI can exit its streaming state. It merged into main on November 30 after 13 checks passed.</td>
    <td><a href="https://github.com/agentscope-ai/agentscope/issues/2110">User report</a> · <a href="https://github.com/agentscope-ai/agentscope/pull/2115">My merged PR</a> · <a href="https://github.com/agentscope-ai/agentscope/commit/26df0b37f56fd12d86b99784c3d781b52582a5cb">Merge commit</a></td>
  </tr>
  <tr>
    <td><b>Hermes Agent · MCP timeouts</b></td>
    <td>My fix and deterministic tests formed the basis of the upstream P0 patch for a timeout loop. The reporter observed about 108 MB/s of memory growth before the gateway ran out of memory.</td>
    <td><a href="https://github.com/NousResearch/hermes-agent/issues/63892">P0 Issue</a> · <a href="https://github.com/NousResearch/hermes-agent/commit/3df8bd3478b96d1665bf390c07630268ae522f7e">Commit</a> · <a href="https://github.com/NousResearch/hermes-agent/pull/67183">Merged PR</a></td>
  </tr>
  <tr>
    <td><b>Mem0 · SDK reliability</b></td>
    <td>My P1 fix made the structured OpenAI provider honor <code>OPENAI_BASE_URL</code> in Mem0’s Python SDK v2.0.13. I also reported a P2 TypeScript cache bug that broke writes for ordinary strings such as <code>toString</code>. Another contributor’s fix shipped in ts-v3.1.7.</td>
    <td><a href="https://github.com/mem0ai/mem0/pull/6322">My merged PR</a> · <a href="https://github.com/mem0ai/mem0/releases/tag/v2.0.13">Python release</a> · <a href="https://github.com/mem0ai/mem0/issues/6323">My P2 report</a> · <a href="https://github.com/mem0ai/mem0/releases/tag/ts-v3.1.7">TypeScript release</a></td>
  </tr>
  <tr>
    <td><b>Spring AI Alibaba · DashScope</b></td>
    <td>I fixed incremental ingestion into existing Bailian knowledge bases and aligned the multimodal endpoint documentation across three repositories. A maintainer also rebased my embedding compatibility fix with authorship preserved.</td>
    <td><a href="https://github.com/spring-ai-alibaba/spring-ai-extensions/pull/286">Ingestion fix</a> · <a href="https://github.com/alibaba/spring-ai-alibaba/pull/4755">Example docs</a> · <a href="https://github.com/spring-ai-alibaba/spring-ai-extensions/commit/ffe9b31963681f75a6382fc78631493a378b9ee9">Credited commit</a> · <a href="https://github.com/spring-ai-alibaba/spring-ai-extensions/releases/tag/v2.1.0.0">Extensions release</a></td>
  </tr>
  <tr>
    <td><b>AfterSaleFlow-Agent</b></td>
    <td>Own project for production-style agent harness, backend workflow, and human-review-gated AI applications.</td>
    <td><a href="https://github.com/Jupiter363/AfterSaleFlow-Agent">Repo</a></td>
  </tr>
  <tr>
    <td><b>shortlink</b></td>
    <td>Own Java service project extended with intelligent delivery and analysis agent capabilities.</td>
    <td><a href="https://github.com/Jupiter363/shortlink">Repo</a></td>
  </tr>
</table>

<details align="left">
<summary>More upstream and community work</summary>

<ul>
  <li>I added <a href="https://github.com/agentscope-ai/agentscope/pull/2106">scroll-to-bottom navigation to AgentScope’s chat UI</a>. The <a href="https://github.com/agentscope-ai/agentscope/releases/tag/v2.0.5">v2.0.5 release</a> lists me as a first-time contributor.</li>
  <li>In FastMCP, I tested <a href="https://github.com/PrefectHQ/fastmcp/issues/4434#issuecomment-4894368318">SSE cancellation and resumption</a>. The reporter <a href="https://github.com/PrefectHQ/fastmcp/issues/4434#issuecomment-5021002653">confirmed the updated client worked</a>. A separate <a href="https://github.com/PrefectHQ/fastmcp/issues/4461#issuecomment-4906051336">cache-key discussion</a> clarified <a href="https://github.com/PrefectHQ/fastmcp/issues/4461#issuecomment-6585528252">how FastMCP caches results across transport formats</a>.</li>
  <li>Other contributors followed up on my work on <a href="https://github.com/alibaba/spring-ai-alibaba/issues/4792#issuecomment-5964852241">multi-worker checkpoints in Spring AI Alibaba</a>, <a href="https://github.com/NousResearch/hermes-agent/issues/86929">attachment ownership in Hermes Kanban</a>, and <a href="https://github.com/openai/codex/issues/33580#issuecomment-5822111039">browser policy on Windows in Codex</a>. I also shared troubleshooting notes in <a href="https://github.com/openai/codex/issues/33525#issuecomment-4991075259">Codex</a> and <a href="https://github.com/jlcodes99/cockpit-tools/issues/1475#issuecomment-4933780219">Cockpit Tools</a>.</li>
  <li>Maintainers closed three of my proposals after other implementations fixed the reported issues. Their notes cover <a href="https://github.com/browser-use/browser-use/pull/5144#issuecomment-5256820812">browser-use redaction</a>, <a href="https://github.com/BerriAI/litellm/pull/32253#issuecomment-6746472715">LiteLLM’s UTF-8 routing preview</a>, and <a href="https://github.com/BerriAI/litellm/pull/32354#issuecomment-6750294503">binary MCP resources</a>.</li>
</ul>
</details>

</div>
