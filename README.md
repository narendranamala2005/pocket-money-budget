# ₹2,000 Pocket Money Budget Plan

An interactive, mobile-friendly personal budget planner built to track pocket money spending, visualize category allocations, and calculate real-time savings.

**Live Demo:** [narendranamala2005.github.io/pocket-money-budget](https://narendranamala2005.github.io/pocket-money-budget/)

## Features

- **Editable Cash Received:** Adjust the starting budget amount dynamically (default: ₹2,000).
- **Live Expense Sliders:** Fine-tune spending caps in ₹25 increments across collapsible categories.
- **Savings Rate Indicator:** Color-coded status badge turns **green** at 20%+ saved (₹400+ from ₹2,000), **amber** under 20%, and **red** when overspent.
- **Visual Breakdown Bar:** Stacked horizontal bar and legend showing exact amounts and percentage shares.
- **Auto-Save Persistence:** Saves your inputs automatically in browser `localStorage` (`pocket_money_budget_v1`).
- **One-Click Reset:** Restore all default values instantly with the **Reset Defaults** button.
- **Responsive Design:** Adapts cleanly to both desktop and mobile screens.

## Default Budget Breakdown

| Category | Item | Default Cap | Share of ₹2,000 |
| --- | --- | --- | --- |
| Tea, Snacks & Outside Food | Tea, Coffee & Snacks | ₹300 | 15.0% |
| Tea, Snacks & Outside Food | Canteen / Outside Meals | ₹350 | 17.5% |
| Travel & Commute | Bus / Train / Metro | ₹300 | 15.0% |
| Travel & Commute | Auto / Short Rides | ₹150 | 7.5% |
| Study & Personal Essentials | Printing & Stationery | ₹150 | 7.5% |
| Study & Personal Essentials | Personal / Small Essentials | ₹150 | 7.5% |
| **Total Planned Spending** | | **₹1,400** | **70.0%** |
| **Amount Saved** | **Unspent Surplus** | **₹600** | **30.0%** |

## Tech Stack

- **HTML5 & CSS3:** Clean, dependency-free layout using CSS custom properties and Flexbox/Grid.
- **Vanilla JavaScript:** Real-time DOM updates, Indian Rupee formatting (`en-IN`), and `localStorage` state management.
- **GitHub Pages:** Static hosting straight from the `main` branch.

## Run Locally

```bash
git clone [https://github.com/narendranamala2005/pocket-money-budget.git](https://github.com/narendranamala2005/pocket-money-budget.git)
cd pocket-money-budget
```

Open `index.html` directly in any web browser—no build step or server required.

## Author

**Namala Narendra**
- GitHub: [@narendranamala2005](https://github.com/narendranamala2005)
- LinkedIn: [linkedin.com/in/namalanarendra](https://www.linkedin.com/in/namalanarendra)
