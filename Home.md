<html>
<body>
<!--StartFragment--><p data-start="305" data-end="462"><strong data-start="305" data-end="323">Project Title:</strong> Smart Personal Finance Tracker with Email Parsing and Forecasting<br data-start="389" data-end="392">
<strong data-start="392" data-end="404">Version:</strong> 1.1<br data-start="408" data-end="411">
<strong data-start="411" data-end="428">Last Updated:</strong> 2025-06-02<br data-start="439" data-end="442">
<strong data-start="442" data-end="453">Author:</strong> Ashish Bhardwaj</p>
<hr data-start="464" data-end="467">
<h2 data-start="469" data-end="496"><strong data-start="472" data-end="496">1. Executive Summary</strong></h2>
<p data-start="498" data-end="918">With the rising complexity of digital transactions, most individuals find it difficult to track expenses across platforms. While financial institutions send transactional emails, these messages go unutilized. This project builds a <strong data-start="729" data-end="771">privacy-first personal finance tracker</strong> that intelligently extracts, organizes, and forecasts user finances directly from their email inbox, ensuring all data processing happens locally.</p>
<hr data-start="920" data-end="923">
<h2 data-start="925" data-end="954"><strong data-start="928" data-end="954">2. Business Objectives</strong></h2>
<ul data-start="956" data-end="1426">
<li data-start="956" data-end="1080">
<p data-start="958" data-end="1080"><strong data-start="958" data-end="970">Extract:</strong> Automatically fetch and parse structured/unstructured financial emails (bills, UPI, card, investments, etc.).</p>
</li>
<li data-start="1081" data-end="1181">
<p data-start="1083" data-end="1181"><strong data-start="1083" data-end="1096">Organize:</strong> Categorize transactions by type (Food, Travel, Shopping, Utilities, etc.) using NLP.</p>
</li>
<li data-start="1182" data-end="1267">
<p data-start="1184" data-end="1267"><strong data-start="1184" data-end="1198">Visualize:</strong> Provide dashboards (monthly expense, merchant distribution, trends).</p>
</li>
<li data-start="1268" data-end="1346">
<p data-start="1270" data-end="1346"><strong data-start="1270" data-end="1283">Forecast:</strong> Use ML to estimate next month’s expenses and detect anomalies.</p>
</li>
<li data-start="1347" data-end="1426">
<p data-start="1349" data-end="1426"><strong data-start="1349" data-end="1361">Control:</strong> Keep everything local with user-controlled credentials and data.</p>
</li>
</ul>
<hr data-start="1428" data-end="1431">
<h2 data-start="1433" data-end="1478"><strong data-start="1436" data-end="1478">3. Functional Requirements (Deep Dive)</strong></h2>
<h3 data-start="1480" data-end="1505">3.1 Email Integration</h3>
<ul data-start="1506" data-end="1802">
<li data-start="1506" data-end="1566">
<p data-start="1508" data-end="1566">OAuth2 login to Gmail (token-based, stored AES-encrypted).</p>
</li>
<li data-start="1567" data-end="1616">
<p data-start="1569" data-end="1616">IMAP fallback option (username/password based).</p>
</li>
<li data-start="1617" data-end="1669">
<p data-start="1619" data-end="1669">Fetch emails based on keyword and sender patterns.</p>
</li>
<li data-start="1670" data-end="1802">
<p data-start="1672" data-end="1690">Supported formats:</p>
<ul data-start="1693" data-end="1802">
<li data-start="1693" data-end="1732">
<p data-start="1695" data-end="1732">HTML emails with tables (e.g., banks)</p>
</li>
<li data-start="1735" data-end="1767">
<p data-start="1737" data-end="1767">Plaintext receipts (e.g., UPI)</p>
</li>
<li data-start="1770" data-end="1802">
<p data-start="1772" data-end="1802">PDF attachments (future scope)</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1804" data-end="1830">3.2 Email Parser Logic</h3>
<ul data-start="1831" data-end="2312">
<li data-start="1831" data-end="1938">
<p data-start="1833" data-end="1847">Preprocessing:</p>
<ul data-start="1850" data-end="1938">
<li data-start="1850" data-end="1894">
<p data-start="1852" data-end="1894">Remove headers/footers, extract body text.</p>
</li>
<li data-start="1897" data-end="1938">
<p data-start="1899" data-end="1938">Convert HTML to plaintext if necessary.</p>
</li>
</ul>
</li>
<li data-start="1939" data-end="2178">
<p data-start="1941" data-end="1956">Parsing engine:</p>
<ul data-start="1959" data-end="2178">
<li data-start="1959" data-end="2005">
<p data-start="1961" data-end="2005">Rule-based regex patterns for known senders.</p>
</li>
<li data-start="2008" data-end="2060">
<p data-start="2010" data-end="2060">NLP-driven fallback with custom NER (using spaCy).</p>
</li>
<li data-start="2063" data-end="2178">
<p data-start="2065" data-end="2082">Extracted fields:</p>
<ul data-start="2087" data-end="2178">
<li data-start="2087" data-end="2178">
<p data-start="2089" data-end="2178">Date, amount, merchant, category (inferred), credit/debit type, channel (UPI, card, etc.)</p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="2179" data-end="2312">
<p data-start="2181" data-end="2207">Parsing engine is modular:</p>
<ul data-start="2210" data-end="2312">
<li data-start="2210" data-end="2270">
<p data-start="2212" data-end="2270">YAML config for sender templates (<code data-start="2246" data-end="2269">email_templates/*.yml</code>)</p>
</li>
<li data-start="2273" data-end="2312">
<p data-start="2275" data-end="2312">User-extensible with no code changes.</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2314" data-end="2355">3.3 Data Model (Backend - Django ORM)</h3>
<pre class="overflow-visible!" data-start="2356" data-end="2856"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">python</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">Transaction</span></span><span>(models.Model):
    user = models.ForeignKey(User)
    timestamp = models.DateTimeField()
    amount = models.DecimalField()
    category = models.CharField()  </span><span><span class="hljs-comment"># Travel, Food, etc.</span></span><span>
    merchant = models.CharField()
    source = models.CharField()  </span><span><span class="hljs-comment"># email sender</span></span><span>
    original_subject = models.TextField()
    email_id = models.CharField()  </span><span><span class="hljs-comment"># UID to prevent duplicate parsing</span></span><span>
    direction = models.CharField()  </span><span><span class="hljs-comment"># Credit or Debit</span></span><span>
    tags = models.ManyToManyField(</span><span><span class="hljs-string">'Tag'</span></span><span>)
</span></span></code></div></div></pre>
<h3 data-start="2858" data-end="2876">3.4 User Flows</h3>
<p data-start="2877" data-end="2897"><strong data-start="2877" data-end="2897">Onboarding Flow:</strong></p>
<ol data-start="2898" data-end="3083">
<li data-start="2898" data-end="2939">
<p data-start="2901" data-end="2939">User installs Docker &amp; runs container.</p>
</li>
<li data-start="2940" data-end="2969">
<p data-start="2943" data-end="2969">Logs in via Gmail or IMAP.</p>
</li>
<li data-start="2970" data-end="3027">
<p data-start="2973" data-end="3027">Backend begins background sync and parsing via Celery.</p>
</li>
<li data-start="3028" data-end="3083">
<p data-start="3031" data-end="3083">User sees parsed transactions populate in dashboard.</p>
</li>
</ol>
<p data-start="3085" data-end="3106"><strong data-start="3085" data-end="3106">Data Review Flow:</strong></p>
<ol data-start="3107" data-end="3231">
<li data-start="3107" data-end="3145">
<p data-start="3110" data-end="3145">Dashboard displays recent expenses.</p>
</li>
<li data-start="3146" data-end="3180">
<p data-start="3149" data-end="3180">User can correct category/tags.</p>
</li>
<li data-start="3181" data-end="3231">
<p data-start="3184" data-end="3231">ML learns from corrections and updates mapping.</p>
</li>
</ol>
<p data-start="3233" data-end="3251"><strong data-start="3233" data-end="3251">Forecast Flow:</strong></p>
<ol data-start="3252" data-end="3427">
<li data-start="3252" data-end="3286">
<p data-start="3255" data-end="3286">User navigates to Forecast tab.</p>
</li>
<li data-start="3287" data-end="3327">
<p data-start="3290" data-end="3327">Selects monthly/weekly forecast view.</p>
</li>
<li data-start="3328" data-end="3427">
<p data-start="3331" data-end="3427">Forecasting model (Prophet) runs on past data and visualizes trend lines + confidence intervals.</p>
</li>
</ol>
<hr data-start="3429" data-end="3432">
<h2 data-start="3434" data-end="3471"><strong data-start="3437" data-end="3471">4. Non-Functional Requirements</strong></h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Requirement | Details
-- | --
Security | AES-encryption of tokens, local-only access, JWT for sessions
Scalability | Designed for single-user performance, can support 10k+ transactions
Reliability | Retry mechanisms for email sync, transaction deduplication logic
Extensibility | Add new email templates easily, ML model plug-and-play
Maintainability | Modular codebase with clean separation of concerns
Portability | Fully Dockerized; runs on Mac, Windows, Linux

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="7199" data-end="7202">
<h2 data-start="7204" data-end="7226"><strong data-start="7207" data-end="7226">9. Deliverables</strong></h2>
<ol data-start="7228" data-end="7479">
<li data-start="7228" data-end="7251">
<p data-start="7231" data-end="7251">Source code (GitHub)</p>
</li>
<li data-start="7252" data-end="7282">
<p data-start="7255" data-end="7282">Docker image &amp; Compose file</p>
</li>
<li data-start="7283" data-end="7323">
<p data-start="7286" data-end="7323">Comprehensive README with screenshots</p>
</li>
<li data-start="7324" data-end="7350">
<p data-start="7327" data-end="7350">Technical documentation</p>
</li>
<li data-start="7351" data-end="7383">
<p data-start="7354" data-end="7383">Unit tests with ≥85% coverage</p>
</li>
<li data-start="7384" data-end="7424">
<p data-start="7387" data-end="7424">Sample parsed data &amp; model evaluation</p>
</li>
<li data-start="7425" data-end="7479">
<p data-start="7428" data-end="7479">MIT License, <code data-start="7441" data-end="7456">citations.cff</code>, and <code data-start="7462" data-end="7479">CONTRIBUTING.md</code></p>
</li>
</ol>
<hr data-start="7481" data-end="7484">
<h2 data-start="7486" data-end="7507"><strong data-start="7489" data-end="7507">10. Appendices</strong></h2>
<h3 data-start="7509" data-end="7544">A. Sample Email Subjects Parsed</h3>
<ul data-start="7545" data-end="7704">
<li data-start="7545" data-end="7605">
<p data-start="7547" data-end="7605"><em data-start="7547" data-end="7605">“Dear customer, ₹5000 debited from your HDFC A/c XX1212”</em></p>
</li>
<li data-start="7606" data-end="7657">
<p data-start="7608" data-end="7657"><em data-start="7608" data-end="7657">“Your Paytm wallet has been credited with ₹350”</em></p>
</li>
<li data-start="7658" data-end="7704">
<p data-start="7660" data-end="7704"><em data-start="7660" data-end="7704">“Zomato payment of ₹625 completed via UPI”</em></p>
</li>
</ul>
<h3 data-start="7706" data-end="7740">B. Sample Dashboard Components</h3>
<ul data-start="7741" data-end="7943">
<li data-start="7741" data-end="7773">
<p data-start="7743" data-end="7773">Donut chart: Spend by category</p>
</li>
<li data-start="7774" data-end="7811">
<p data-start="7776" data-end="7811">Line chart: Month-on-month expenses</p>
</li>
<li data-start="7812" data-end="7877">
<p data-start="7814" data-end="7877">Table: Parsed transactions with filters (amount, category, tag)</p>
</li>
<li data-start="7878" data-end="7904">
<p data-start="7880" data-end="7904">Timeline: Daily expenses</p>
</li>
<li data-start="7905" data-end="7943">
<p data-start="7907" data-end="7943">Forecast Chart: Predicted vs. actual</p></li></ul><!--EndFragment-->
</body>
</html>