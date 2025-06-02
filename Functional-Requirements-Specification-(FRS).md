<html>
<body>
<!--StartFragment--><h2 data-start="375" data-end="397"><strong data-start="378" data-end="397">1. Introduction</strong></h2>
<p data-start="399" data-end="768">The <strong data-start="403" data-end="437">Smart Personal Finance Tracker</strong> is a privacy-first application that automatically fetches transaction emails from a user's inbox, parses them intelligently using NLP and pattern matching, stores structured transaction data, categorizes it, visualizes spending patterns, and forecasts future expenses. This document captures all functional capabilities in detail.</p>
<hr data-start="770" data-end="773">
<h2 data-start="775" data-end="790"><strong data-start="778" data-end="790">2. Scope</strong></h2>
<p data-start="792" data-end="916">The scope of this document is to define all <strong data-start="836" data-end="861">user-visible features</strong> and <strong data-start="866" data-end="890">backend capabilities</strong> that collectively enable:</p>
<ul data-start="917" data-end="1122">
<li data-start="917" data-end="961">
<p data-start="919" data-end="961">Secure email integration (Gmail API, IMAP)</p>
</li>
<li data-start="962" data-end="1011">
<p data-start="964" data-end="1011">Transaction extraction from unstructured emails</p>
</li>
<li data-start="1012" data-end="1040">
<p data-start="1014" data-end="1040">Categorization and tagging</p>
</li>
<li data-start="1041" data-end="1067">
<p data-start="1043" data-end="1067">Visualization dashboards</p>
</li>
<li data-start="1068" data-end="1098">
<p data-start="1070" data-end="1098">Forecasting monthly expenses</p>
</li>
<li data-start="1099" data-end="1122">
<p data-start="1101" data-end="1122">Fully local operation</p>
</li>
</ul>
<hr data-start="1124" data-end="1127">
<h2 data-start="1129" data-end="1153"><strong data-start="1132" data-end="1153">3. Actors &amp; Roles</strong></h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Actor | Description
-- | --
End User | Individual using the tool on their personal machine
Email Parser Engine | Automated component extracting transaction data
ML Engine | Predicts future expenses and detects anomalies
Admin (Dev/Power User) | Can define new email parsing templates

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<ul data-start="6110" data-end="6313">
<li data-start="6110" data-end="6142">
<p data-start="6112" data-end="6142">Parsing template editor (YAML)</p>
</li>
<li data-start="6143" data-end="6167">
<p data-start="6145" data-end="6167">Auto-refresh frequency</p>
</li>
<li data-start="6168" data-end="6187">
<p data-start="6170" data-end="6187">Category mappings</p>
</li>
<li data-start="6188" data-end="6239">
<p data-start="6190" data-end="6239">Delete token/logout |<br>
| <strong data-start="6214" data-end="6237">Acceptance Criteria</strong> |</p>
</li>
<li data-start="6240" data-end="6277">
<p data-start="6242" data-end="6277">Template editor updates YAML safely</p>
</li>
<li data-start="6278" data-end="6313">
<p data-start="6280" data-end="6313">Settings persist between sessions</p>
</li>
</ul>
<hr data-start="6315" data-end="6318">
<h2 data-start="6320" data-end="6349"><strong data-start="6323" data-end="6349">5. System Requirements</strong></h2>
<h3 data-start="6351" data-end="6380">5.1 Hardware Requirements</h3>
<ul data-start="6381" data-end="6460">
<li data-start="6381" data-end="6399">
<p data-start="6383" data-end="6399">RAM: 4GB minimum</p>
</li>
<li data-start="6400" data-end="6460">
<p data-start="6402" data-end="6460">Disk: 500MB for container + 100MB per year of transactions</p>
</li>
</ul>
<h3 data-start="6462" data-end="6491">5.2 Software Requirements</h3>
<ul data-start="6492" data-end="6596">
<li data-start="6492" data-end="6521">
<p data-start="6494" data-end="6521">OS: Windows / Linux / macOS</p>
</li>
<li data-start="6522" data-end="6536">
<p data-start="6524" data-end="6536">Python 3.10+</p>
</li>
<li data-start="6537" data-end="6571">
<p data-start="6539" data-end="6571">Docker Engine (if containerized)</p>
</li>
<li data-start="6572" data-end="6596">
<p data-start="6574" data-end="6596">Optional: Gmail access</p>
</li>
</ul>
<hr data-start="6598" data-end="6601">
<h2 data-start="6603" data-end="6623"><strong data-start="6606" data-end="6623">6. Interfaces</strong></h2>
<h3 data-start="6625" data-end="6646">6.1 UI Interfaces</h3>
<ul data-start="6647" data-end="6743">
<li data-start="6647" data-end="6692">
<p data-start="6649" data-end="6692">React frontend served from <code data-start="6676" data-end="6692">/app/frontend/</code></p>
</li>
<li data-start="6693" data-end="6743">
<p data-start="6695" data-end="6743">API endpoints (REST) exposed from Django <code data-start="6736" data-end="6743">/api/</code></p>
</li>
</ul>
<h3 data-start="6745" data-end="6766">6.2 External APIs</h3>
<ul data-start="6767" data-end="6828">
<li data-start="6767" data-end="6810">
<p data-start="6769" data-end="6810">Gmail API (OAuth2, Read-only Gmail scope)</p>
</li>
<li data-start="6811" data-end="6828">
<p data-start="6813" data-end="6828">IMAP (fallback)</p>
</li>
</ul>
<hr data-start="6830" data-end="6833">
<h2 data-start="6835" data-end="6872"><strong data-start="6838" data-end="6872">7. Assumptions and Constraints</strong></h2>
<ul data-start="6874" data-end="7046">
<li data-start="6874" data-end="6929">
<p data-start="6876" data-end="6929">Only financial emails in English are supported in v1.</p>
</li>
<li data-start="6930" data-end="6980">
<p data-start="6932" data-end="6980">User must give permission to access their email.</p>
</li>
<li data-start="6981" data-end="7046">
<p data-start="6983" data-end="7046">All data is processed locally; no cloud support is implemented.</p></li></ul><!--EndFragment-->
</body>
</html>