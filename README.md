# Learning Logs — Week 6 Advanced JSTL Workshop

## Applying c:out, fmt:formatDate, and c:choose to Entry and Auth Pages

> **In the Tutorial, you enhanced topic pages with advanced JSTL — and discovered an XSS vulnerability on the entry page.** Now fix it, and apply the same patterns to every page that displays user input.

---

## Why This Workshop Matters

In the Tutorial, you added `<c:out>` to topic pages — and saw something alarming:

> Creating a topic named `<script>alert('xss')</script>` was **safe** on topic-list.jsp (c:out escaped it), but **dangerous** on entry-list.jsp (raw `${topic.name}` executed the script).

**The same data, safe on one page, dangerous on another.** This workshop fixes that — and extends XSS protection to **every page** in the app.

| Page | What's Vulnerable | What You'll Fix |
|------|------------------|----------------|
| `entry-list.jsp` | `${topic.name}`, `${entry.title}`, `${entry.text}`, `${entry.link}`, raw dates | c:out + fmt:formatDate + size() |
| `entry-add-edit.jsp` | `${error}`, `${topic.name}`, `${entry.title}`, `${entry.text}`, `${entry.link}`, `${entry.image}` | c:choose + c:out |
| `register.jsp` | `${error}`, `${param.username}`, `${param.email}` | c:out (reflected XSS) |
| `login.jsp` | `${error}`, `${param.username}` | c:out (reflected XSS) |

---

## What's Already Done

**Everything** from the Tutorial is provided complete — including the enhanced topic pages:

| Category | Files | Status |
|----------|-------|--------|
| Topic pages | `topic-list.jsp` (with fmt, c:out, size), `topic-add-edit.jsp` (with c:choose, c:out) | Enhanced (Tutorial) |
| Error handling | `error404.jsp`, `web.xml` error-page config, `error.css` | Done (Tutorial) |
| Entities | `Topic.java`, `Entry.java`, `User.java` | Provided |
| DAOs | `TopicDao`/`Impl`, `EntryDao`/`Impl`, `UserDao`/`Impl` | Provided |
| Servlets | `TopicServlet`, `EntryServlet`, `RegisterServlet`, `LoginServlet` | Provided |
| Utils | `DatabaseConnection`, `ValidationUtil`, `PasswordUtil` | Provided |
| CSS | `main.css`, `topic-list.css`, `topic-add.css`, `entry-list.css`, `entry-add.css`, `auth.css`, `error.css` | Provided |
| SQL | `learninglog.sql`, `seed.sql` | Provided |
| References | EL, JSTL overview, core tags, formatting tags, error pages | Provided |

> **Use the Tutorial's topic pages as your reference.** Each workshop TODO applies the same pattern you already used on topic pages — just to a different file.

---

## What You'll Build

8 TODOs across 4 files:

| # | File | What You'll Build |
|---|------|-------------------|
| 1 | `entry-list.jsp` | Add `fmt` taglib directive |
| 2 | `entry-list.jsp` | Display entry count using `${entries.size()}` |
| 3 | `entry-list.jsp` | Use `<c:out>` for topic name — **fixes the XSS vulnerability from the Tutorial** |
| 4 | `entry-list.jsp` | Format dates with `<fmt:formatDate>` + use `<c:out>` for entry title, text, link |
| 5 | `entry-add-edit.jsp` | Use `<c:choose>/<c:when>` for error/success display + `<c:out>` for messages and topic name |
| 6 | `entry-add-edit.jsp` | Use `<c:out>` for pre-filled form values (title, text, link, image) |
| 7 | `register.jsp` | Use `<c:out>` for error message + pre-filled username and email |
| 8 | `login.jsp` | Use `<c:out>` for error message + pre-filled username |

---

## Architecture

### What Changes This Week

```
Week 6 Workshop enhances 4 JSP files — no servlet or DAO changes:

Entry pages (same enhancements as Tutorial's topic pages):
Browser → EntryServlet (unchanged) → entry-list.jsp (ENHANCED)
                                   → entry-add-edit.jsp (ENHANCED)

Auth pages (c:out for reflected XSS protection):
Browser → RegisterServlet (unchanged) → register.jsp (ENHANCED)
Browser → LoginServlet (unchanged)    → login.jsp (ENHANCED)
```

### XSS Protection Coverage (After Workshop)

```
BEFORE (Tutorial only):                AFTER (Tutorial + Workshop):
  topic-list.jsp      ✅ c:out           topic-list.jsp      ✅ c:out
  topic-add-edit.jsp  ✅ c:out           topic-add-edit.jsp  ✅ c:out
  entry-list.jsp      ❌ RAW             entry-list.jsp      ✅ c:out
  entry-add-edit.jsp  ❌ RAW             entry-add-edit.jsp  ✅ c:out
  register.jsp        ❌ RAW             register.jsp        ✅ c:out
  login.jsp           ❌ RAW             login.jsp           ✅ c:out
```

### Two Types of XSS Fixed

```
1. STORED XSS (entry pages):
   Attacker saves <script> in topic name → stored in database →
   displayed on entry-list.jsp → script executes!
   Fix: <c:out value="${topic.name}" /> escapes the output

2. REFLECTED XSS (auth pages):
   Attacker crafts URL with malicious username parameter →
   ${param.username} echoes it into the page → script executes!
   Fix: <c:out value='${param.username}' default='' /> escapes the output
```

---

## Project Structure

```
learning-logs-web-jsp-jstl-workshop/
├── pom.xml                                    WAR packaging + Jakarta EE deps
├── sql/
│   ├── learninglog.sql                        Database schema
│   └── seed.sql                               Sample data
├── references/                                EL, JSTL, and error page guides
├── src/main/
│   ├── java/com/learninglogs/
│   │   ├── controller/
│   │   │   ├── TopicServlet.java              Provided
│   │   │   ├── EntryServlet.java              Provided
│   │   │   ├── RegisterServlet.java           Provided
│   │   │   └── LoginServlet.java              Provided
│   │   ├── entity/
│   │   │   ├── Topic.java                     Provided
│   │   │   ├── Entry.java                     Provided
│   │   │   └── User.java                      Provided
│   │   ├── dao/
│   │   │   ├── TopicDao.java                  Provided
│   │   │   ├── TopicDaoImpl.java              Provided
│   │   │   ├── EntryDao.java                  Provided
│   │   │   ├── EntryDaoImpl.java              Provided
│   │   │   ├── UserDao.java                   Provided
│   │   │   └── UserDaoImpl.java               Provided
│   │   └── utils/
│   │       ├── DatabaseConnection.java        Provided
│   │       ├── ValidationUtil.java            Provided
│   │       └── PasswordUtil.java              Provided
│   └── webapp/
│       ├── error404.jsp                       Provided (from Tutorial)
│       ├── static/
│       │   ├── css/
│       │   │   ├── main.css                   Provided
│       │   │   ├── topic-list.css             Provided
│       │   │   ├── topic-add.css              Provided
│       │   │   ├── entry-list.css             Provided
│       │   │   ├── entry-add.css              Provided
│       │   │   ├── auth.css                   Provided
│       │   │   └── error.css                  Provided
│       │   ├── images/book.png                Provided
│       │   └── js/                            Empty (future use)
│       └── WEB-INF/
│           ├── views/
│           │   ├── topic-list.jsp             Provided (Enhanced in Tutorial — use as reference)
│           │   ├── topic-add-edit.jsp         Provided (Enhanced in Tutorial — use as reference)
│           │   ├── entry-list.jsp             ★ TODOs 1-4
│           │   ├── entry-add-edit.jsp         ★ TODOs 5-6
│           │   ├── register.jsp               ★ TODO 7
│           │   └── login.jsp                  ★ TODO 8
│           └── web.xml                        Provided (with error-page config from Tutorial)
```

---

## TODO List

### Entry List Page (`WEB-INF/views/entry-list.jsp`)

| # | Title | What You Build | Tutorial Reference |
|---|-------|---------------|-------------------|
| 1 | Add fmt Taglib Directive | `<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>` | Tutorial TODO 1 |
| 2 | Display Entry Count | `${entries.size()}` in the navbar title | Tutorial TODO 3 |
| 3 | XSS-Safe Topic Name + Search Keyword (The Fix!) | `<c:out>` for `${topic.name}` and `${searchKeyword}` | Tutorial TODO 4 |
| 4 | Format Dates + XSS-Safe Entry Fields | `<fmt:formatDate>` for dates + `<c:out>` for title, text, link | Tutorial TODOs 2 + 4 |

### Add/Edit Entry Page (`WEB-INF/views/entry-add-edit.jsp`)

| # | Title | What You Build | Tutorial Reference |
|---|-------|---------------|-------------------|
| 5 | Error/Success with c:choose + c:out | `<c:choose>/<c:when>` replacing `<c:if>` + `<c:out>` for messages and topic name | Tutorial TODO 5 |
| 6 | XSS-Safe Form Values | `<c:out value='${entry.title}' default='' />` in all 4 input values | Tutorial TODO 6 |

### Auth Pages (`WEB-INF/views/register.jsp` + `login.jsp`)

| # | Title | What You Build | New Concept |
|---|-------|---------------|-------------|
| 7 | XSS-Safe Registration Form | `<c:out>` for `${error}`, `${param.username}`, `${param.email}` | Reflected XSS via `${param.*}` |
| 8 | XSS-Safe Login Form | `<c:out>` for `${error}`, `${param.username}` | Same reflected XSS pattern |

---

## Key Concepts

### Stored XSS vs Reflected XSS

| | Stored XSS | Reflected XSS |
|---|---|---|
| **How it works** | Attacker saves malicious input in database | Attacker crafts a malicious URL |
| **Where payload lives** | In the database (persists across requests) | In the request URL/body (one-time) |
| **Example** | Topic named `<script>alert('xss')</script>` | URL with `?username=<script>...` |
| **Affected pages** | entry-list.jsp, entry-add-edit.jsp | register.jsp, login.jsp |
| **Fix** | `<c:out value="${topic.name}" />` | `<c:out value='${param.username}' default='' />` |

Both types are fixed by the same solution: **`<c:out>` escapes HTML characters**.

### `<c:out>` in Form Value Attributes

When using c:out inside an HTML attribute like `value="..."`, use **single quotes** for the c:out attributes:

```jsp
<%-- CORRECT — single quotes inside double quotes --%>
value="<c:out value='${entry.title}' default='' />"

<%-- WRONG — double quotes would break the HTML attribute --%>
value="<c:out value="${entry.title}" default="" />"
```

### `<c:out>` for Textarea Content

Textareas don't use a `value` attribute — content goes between the tags:

```jsp
<%-- Input field — c:out inside value attribute --%>
<input value="<c:out value='${entry.title}' default='' />" />

<%-- Textarea — c:out between opening and closing tags --%>
<textarea><c:out value="${entry.text}" default="" /></textarea>
```

### `<c:out>` vs `${...}` — When to Use Each

| | `${expression}` | `<c:out value="${expression}" />` |
|---|---|---|
| **Output** | Raw — no escaping | HTML-escaped |
| **XSS Safe?** | No | Yes |
| **Use for** | Non-user data (context paths, IDs) | **All user-provided data** |
| **What it escapes** | Nothing | `< > & " '` |

**Rule of thumb:** If the data came from a user (topic names, entry titles, form inputs, URL parameters), use `<c:out>`. If it's system-generated (IDs, paths, counts), `${...}` is fine.

### Complete XSS Protection Checklist

After this workshop, every user-facing value in the app is protected:

| Expression | Where Used | Risk | Fix |
|------------|-----------|------|-----|
| `${topic.name}` | topic-list, entry-list, entry-add-edit | Stored XSS | `<c:out value="${topic.name}" />` |
| `${entry.title}` | entry-list, entry-add-edit | Stored XSS | `<c:out value="${entry.title}" />` |
| `${entry.text}` | entry-list, entry-add-edit | Stored XSS | `<c:out value="${entry.text}" />` |
| `${entry.link}` | entry-list, entry-add-edit | Stored XSS | `<c:out value="${entry.link}" />` |
| `${entry.image}` | entry-add-edit | Stored XSS | `<c:out value='${entry.image}' />` |
| `${param.username}` | register, login | Reflected XSS | `<c:out value='${param.username}' />` |
| `${param.email}` | register | Reflected XSS | `<c:out value='${param.email}' />` |
| `${searchKeyword}` | entry-list, topic-list | Reflected XSS | `<c:out value='${searchKeyword}' />` |
| `${error}` | all form pages | Depends on source | `<c:out value="${error}" />` |

---

## Database Setup

> **Note:** If you already have the `learning_logs` database from the Tutorial, no changes needed — the schema is the same.

1. Start **MySQL** in XAMPP
2. Open **phpMyAdmin** (`http://localhost/phpmyadmin`)
3. Click the `learning_logs` database (or create it if it doesn't exist)
4. **Import** tab → Choose `sql/learninglog.sql` → Import
5. **Import** tab → Choose `sql/seed.sql` → Import

The seed data includes a test user:
- **Username:** `testuser`
- **Password:** `Test@123`

---

## Getting Started

### Prerequisites

- **XAMPP** running (MySQL only — for the database)
- **IntelliJ IDEA Ultimate**
- **Java 25** installed

### Step 1: Setup Database

Follow the [Database Setup](#database-setup) instructions above (skip if already done from Tutorial).

### Step 2: Study the Tutorial's Topic Pages (Your Reference)

Before writing code, open the **provided topic pages** to see the patterns you'll apply:

- **`topic-list.jsp`** — See how `<fmt:formatDate>`, `${topics.size()}`, and `<c:out>` are used
- **`topic-add-edit.jsp`** — See how `<c:choose>/<c:when>` and `<c:out>` with `default` attribute work

These are your templates — the workshop TODOs apply the **exact same patterns** to different files.

### Step 3: Complete the TODOs

Work through the TODOs in order:

1. **TODOs 1-4** — `entry-list.jsp`: Add fmt taglib, show count, fix XSS topic name, format dates + escape entry fields
2. **TODOs 5-6** — `entry-add-edit.jsp`: Use c:choose for messages, c:out for form values
3. **TODO 7** — `register.jsp`: Add c:out for error message and form values
4. **TODO 8** — `login.jsp`: Add c:out for error message and form value

### Step 4: Build and Run

Compile first to check for errors:
```
mvn clean compile
```

Then build and run:
```
mvn clean package cargo:run
```

- First run downloads Tomcat automatically (~30 seconds)
- Wait for: `Tomcat 10.x Embedded is started`
- Visit `http://localhost:9090/learning-logs/topic`
- Press `Ctrl+C` to stop the server

> **Port note:** The default port is **9090** (not 8080) to avoid conflicts with other apps. If 9090 is also in use, override it:
> ```
> mvn clean package cargo:run -Dcargo.servlet.port=9191
> ```

---

## Test Cases

| # | Test | Expected Result |
|---|------|----------------|
| 1 | Entry list shows formatted dates | "Mar 24, 2026" format (not raw timestamp) |
| 2 | Entry list shows count in navbar | "Entries List (3)" or similar |
| 3 | Click XSS topic to view entries | **No alert popup!** Topic name displayed as escaped text (was dangerous before) |
| 4 | Entry with `<b>bold</b>` in title | Displayed as text, not bold — c:out escapes it |
| 5 | Edit entry — form shows pre-filled values escaped | No XSS in form input values |
| 6 | Submit invalid entry (empty title) | Red error message via c:choose |
| 7 | Register with `<script>` in username, submit with mismatched passwords | Error shown, username displayed as escaped text (not executed) |
| 8 | Login with `" onfocus="alert(1)` as username, wrong password | Error shown, malicious username safely escaped in form value |
| 9 | All existing topic CRUD still works | Add, edit, delete, search — unaffected |
| 10 | All existing entry CRUD still works | Add, edit, delete, search — unaffected |
| 11 | Login and register still work normally | Unaffected by c:out enhancements |
| 12 | Custom 404 page still works | Visit `/learning-logs/nonexistent` — custom page shows |

> **Test 3 — The Payoff:** In the Tutorial, clicking the XSS topic triggered an alert popup on the entry page. After completing TODO 3, the same topic name is safely escaped. **This is the moment the security lesson clicks — c:out protects the page.**

---

## Progress Tracker

### Entry List Page
- [ ] **TODO 1** — entry-list.jsp: Add `<%@ taglib prefix="fmt" uri="jakarta.tags.fmt" %>`
- [ ] **TODO 2** — entry-list.jsp: Show entry count with `${entries.size()}`
- [ ] **TODO 3** — entry-list.jsp: Use `<c:out>` for `${topic.name}` and `${searchKeyword}` — **THE XSS FIX**
- [ ] **TODO 4** — entry-list.jsp: Format dates with `<fmt:formatDate>` + `<c:out>` for title, text, link

### Add/Edit Entry Page
- [ ] **TODO 5** — entry-add-edit.jsp: Replace `<c:if>` with `<c:choose>/<c:when>` for error/success + c:out for topic name
- [ ] **TODO 6** — entry-add-edit.jsp: Use `<c:out>` with `default` attribute in all 4 form field values

### Auth Pages
- [ ] **TODO 7** — register.jsp: Use `<c:out>` for `${error}`, `${param.username}`, `${param.email}`
- [ ] **TODO 8** — login.jsp: Use `<c:out>` for `${error}`, `${param.username}`

### Final Checks
- [ ] `mvn clean compile` builds without errors
- [ ] `mvn clean package cargo:run` starts Tomcat successfully
- [ ] Entry list shows formatted dates (not raw timestamps)
- [ ] Entry list shows entry count in navbar
- [ ] XSS topic name is escaped on entry page (no alert popup)
- [ ] Entry title/text/link are escaped with c:out
- [ ] Edit entry form pre-fills all 4 values safely with c:out
- [ ] c:choose shows error OR success (not both)
- [ ] Register form escapes username and email on validation error
- [ ] Login form escapes username on authentication error
- [ ] All existing CRUD, login, and register features still work
- [ ] Custom 404 page still works

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `The absolute uri: [jakarta.tags.fmt] cannot be resolved` | Wrong taglib URI or missing directive | Use `uri="jakarta.tags.fmt"` (not `java.sun.com`). Check TODO 1 |
| `fmt:formatDate` shows nothing | `createdAt` is null | Check that entries in the database have `created_at` timestamps |
| c:out in value attribute shows literal tags | Quote mismatch | Use single quotes inside: `value="<c:out value='${...}' default='' />"` |
| Form value attribute breaks with quotes in data | Raw EL in value | Switch to `<c:out>` — it escapes quotes automatically |
| Textarea shows literal `<c:out .../>` text | Missing core taglib directive | Check `<%@ taglib prefix="c" uri="jakarta.tags.core" %>` at top |
| XSS alert still triggers on entry page | TODO 3 not applied | Check `<h2>` uses `<c:out value="${topic.name}" />` not raw `${topic.name}` |
| Register/login c:out not working | Forgot default attribute | Use `value="<c:out value='${param.username}' default='' />"` |
| c:choose shows nothing | Both error and success are empty | That's correct — nothing to show. Test by submitting an empty entry title |

---

*Informatics College Pokhara — Java Programming By Sandesh Hamal*
