# Audit

**Audit** provides the full history of activity in CLM, split across three logs: **Operation Logs**, **Discovery Logs**, and **API Key Logs**.

## Operation Logs

Every action performed by an operator or the system.

From the sidebar, select **Audit → Operation Logs**.

![Operation Logs overview](images/audit_logs_page_overview.png)

| Column | Description |
|---|---|
| Sr# | Row number. |
| Action | The HTTP method / action performed, e.g. `GET`, `POST`. |
| Target | What the action targeted, e.g. `AUTH`. |
| Date/Time | When the action occurred. |
| IP Address | Source IP. |
| Operator Agent | The client's user agent string. |
| Status | `Pass` or a failure indicator. |
| View | Opens the full log detail. |

Click the **eye** icon on any row to see the full detail, including the raw request:

![Operation log detail](images/operation_log_detail.png)

The detail dialog shows **Action**, **Target**, **Date/Time**, **Status**, and a raw JSON block with the request method, path, query string, and headers — useful when investigating exactly what a client sent.

## Discovery Logs

Every run of every [discovery profile](discovery.md). Each run has its own row, so a task that runs on a schedule shows one row per run.

From the sidebar, select **Audit → Discovery Logs**.

![Discovery Logs overview](images/Discovery_logs_overview.png)

Use **Search** and the **Source** filter to narrow the list. **New discovery** opens [Discovery Profiles](discovery.md) to create a task.

| Column | Description |
|---|---|
| Name | The discovery task's name. |
| Type | Which discovery source ran (SSL, SSH, AWS, EJBCA, GlobalSign, etc.). |
| Started | When the run started. |
| Duration | How long the run took. |
| Triggered by | Who or what started the run. |
| Status | **Pending**, **Running**, **Completed**, **Failed**, or **Cancelled**, with the counts **Found**, **Errors** and **Unreachable**. A running scan shows its progress. |
| Actions | Open the run's **Log Details**. |

**Log Details** shows the run's name, type, trigger, who triggered it, start and finish times, duration, counts, its **Input parameters**, and its **Results**.

## API Key Logs

Every request made using an [API key](api_keys.md).

From the sidebar, select **Audit → API Key Logs**.

![API Key Logs overview](images/api_key_logs_overview.png)

| Column | Description |
|---|---|
| No. | Row number. |
| Method | HTTP method used. |
| Endpoint | The API endpoint called. |
| Status | HTTP response status. |
| Resp. Time | Response time. |
| IP | Source IP. |
| Operator Agent | The calling client's user agent string. |
| Date/Time | When the call was made. |
| Actions | View full request/response detail. |

All three logs support **Clear All** to reset any active filters, and column-header sorting where indicated.
