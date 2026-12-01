# 💸 Expense Tracker

A simple, good-looking web app to record daily expenses, see where the money goes, and stay within a monthly budget.

**Live demo:** https://vijaykumary1318-int.github.io/expense-tracker/

## Problem
People often lose track of their spending and are surprised at the end of the month. This app makes it easy to log every expense and understand spending habits at a glance.

## Features
- Add, edit and delete expenses (title, amount, category, date, paid to)
- Total spent, this month’s spending, biggest expense, top category
- Monthly budget with a progress bar and an over-budget warning
- Donut chart of spending by category
- “Paid to” chart showing who received the most money
- Search, filter by category and sort (newest, oldest, highest, lowest)
- Light and dark theme
- Data is saved in the browser (`localStorage`), so it stays after refresh
- Responsive design for mobile and desktop

## Tech stack
- HTML, CSS, JavaScript (no frameworks, no build step)
- `localStorage` for data storage
- Google Fonts (Syne, Manrope)

## How it works
1. Each expense is an object: `{ id, title, payee, amount, category, date }`.
2. All expenses live in an array, saved to `localStorage` as JSON after every change.
3. On page load the array is read back, then `render()` recalculates the totals and charts and redraws the list.
4. CRUD functions: `addOrUpdate()`, `startEdit(id)`, `del(id)`.

## How to run
1. Download or clone this repository.
2. Open `index.html` in any browser. No installation needed.

## Future improvements
- Login and cloud database (Node.js + MongoDB or Spring Boot + MySQL)
- Export to CSV or PDF
- Recurring expenses and monthly reports
- Installable as a PWA

## Screenshots
_Add 2 or 3 screenshots here (dashboard, add form, charts, dark and light theme)._

## Author
Yerikala Vijaya Kumar
