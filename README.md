**Decision Compass — DEC-03**

**What is the project about?**

The Ministry of Finance works with many economic reports. Analysts need to read them, compare older information with recent developments, and understand the potential impact on Egypt.

The project is an AI application that helps analysts complete this work.

**What will the application do?**

- Find relevant information in reports.
- Compare historical data and forecasts with newer information.
- Prepare a clear report with supporting sources.
- Allow the analyst to review and edit the report.

**A simple example**

An analyst asks:

> “How have global wheat prices changed, and what could this mean for Egypt?”

The application shows the price changes, retrieves relevant information, and produces a draft analysis. If information is missing, it explains the gap instead of guessing.

**What will the final product look like?**

A website with a question box, charts, source references, and an editable report. The analyst reviews the results before using them.

The official project requires Arabic and English support, reports, and dashboards. [Official project details](https://impacthackathon.itida.gov.eg/tracks/DEC-03)

---

**The application has five connected parts:**

**1. Data preparation**

There are two types of data:

- **PDF reports and text:** Extract the content, divide it into smaller sections, and keep the source name, date, and page number with each section.
- **Price tables and indicators:** Clean the data and standardize dates and units so it can be used for calculations.

Reports provide context and explanations. Tables provide the numbers used in the analysis.

**2. Searching the reports — RAG**

When the user asks a question, the system searches for relevant sections in the reports.

For example:

> “What explains the change in wheat prices?”

An **embedding model** converts the question and document sections into numerical representations. These help the system search by meaning and retrieve relevant passages with their sources.

**3. Calculations and analysis — Python tools**

Predefined Python functions will handle tasks such as:

- Calculating percentage changes between two periods.
- Comparing average prices.
- Preparing data for charts.
- Calculating hypothetical scenarios using the user’s assumptions.

The code performs the calculations, and the LLM uses the results in its explanation. The first version will use tested functions rather than generate new code for every question.

**4. Writing the answer — LLM**

The language model receives:

**The user’s question + retrieved passages + calculation results**

It uses these inputs to write a clear report with references. The report separates supported facts from assumptions and identifies any missing information.

**5. User interface**

The application will include:

- A question box and period selection.
- The answer and relevant charts.
- The sources supporting the answer.
- An area for reviewing and editing the report.

---

**How the parts work together**

The user asks:

> “Compare wheat prices across these two periods and explain the changes.”

The application follows this process:

- **Tables → Python calculates the differences.**
- **Reports → RAG retrieves relevant explanations and evidence.**
- **Both results → The LLM writes a sourced explanation → The application displays it.**

**What needs to be tested?**

Three main checks:

- Did the search retrieve the right evidence?
- Are the calculations correct?
- Does the evidence support the explanation?

**The first version**

Start with one topic, a small collection of reports, one price dataset, and one comparison task that works from beginning to end. Once that works reliably, expand the application’s coverage and features.
