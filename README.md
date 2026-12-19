# SPM 2027 Study Dashboard

A clean blue-and-white study dashboard that shows where every SPM subject stands today compared with your target, so you can spend your study hours on the subjects that need them most.

## Live Demo

https://jolin-ux.github.io/SPM-2027-Study-Dashboard/

## Problem & Solution

**The Problem:** Marks sit in exam papers, study hours sit in your head, and it is hard to tell which subjects are slipping. Without one clear picture, you can end up revising the subjects you already like and avoiding the ones that need the most work.

**The Solution:** This dashboard puts all 10 SPM subjects in one place. Summary cards show your average, strongest and weakest subject, and total study hours. A bar chart compares current and target marks, and an editable table with progress bars shows how close each subject is to its target. Change a number and everything updates instantly.

## Key Features

- **Summary Cards**: Average Mark, Highest Subject, Weakest Subject and Total Study Hours for the week.
- **Current vs Target Chart**: A bar chart that compares the current mark and the target mark for each subject.
- **Editable Table**: Edit current mark, target mark, study hours and status directly in the table. The cards, chart and progress bars update automatically.
- **Progress Bars**: Each subject shows what percentage of its target mark you have reached.
- **Status Filter**: Show All, Need Focus, On Track or Excellent subjects.
- **Subject Search**: Type a subject name to find it quickly.
- **Dark Mode**: A toggle for light and dark themes. Your choice is remembered on your device.
- **Mobile Friendly**: Responsive layout with a scrollable chart and table on small screens.

## Subjects Tracked

Bahasa Melayu, English, Mathematics, Sejarah, Add Math, Chemistry, Biology, Physics, Moral and Computer Science.

## Tech Stack

- **HTML5**: Semantic structure in a single file
- **CSS3**: Custom properties for the blue gradient theme and dark mode, with no framework
- **Vanilla JavaScript**: Zero-dependency logic for stats, filtering, search and live updates
- **Inline SVG**: Hand-built bar chart
- **localStorage**: Remembers your light or dark mode choice
- **Google Fonts**: Plus Jakarta Sans

## How to Run

1. Download or clone the repo: `git clone https://github.com/Jolin-ux/SPM-2027-Study-Dashboard.git`
2. Open `index.html` in any modern browser.
3. Edit the marks, targets and hours in the table to match your own results.

## Note

Edited marks are not saved yet, so refreshing the page resets them to the starting values. To change the starting values, edit the `data` list near the bottom of the HTML file.

## Author

Built by Jolin for SPM 2027.
