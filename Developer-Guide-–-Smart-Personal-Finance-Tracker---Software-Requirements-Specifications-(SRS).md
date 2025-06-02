<html>
<body>
<!--StartFragment--><h2 data-start="228" data-end="246"><strong data-start="231" data-end="246">1. Overview</strong></h2>
<p data-start="248" data-end="488">This guide is for developers contributing to the <strong data-start="297" data-end="331">Smart Personal Finance Tracker</strong> project. It focuses on technical architecture, module-level behavior, integration patterns, coding practices, and deployment instructions for local systems.</p>
<hr data-start="490" data-end="493">
<h2 data-start="495" data-end="526"><strong data-start="498" data-end="526">2. Architecture Overview</strong></h2>
<h3 data-start="528" data-end="557"><strong data-start="532" data-end="557">2.1 System Components</strong></h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Layer | Stack | Responsibility
-- | -- | --
Frontend | React + Tailwind CSS | User interface and data visualizations
Backend | Django + Django REST | API layer and business logic
ML Layer | Facebook Prophet | Category-wise forecasting
NLP Layer | Regex + spaCy | Entity extraction from email content
DB | PostgreSQL | Persistent storage
Jobs | Celery + Redis | Periodic background tasks

</div></div><!--EndFragment-->
</body>
</html>