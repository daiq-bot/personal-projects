# Construction Engineering Interactive Teaching Tools

## Overview

Two browser-based interactive engineering education tools built for construction engineering and management coursework at Oregon State University. Both tools run client-side with zero external runtime dependencies and pair quantitative engineering logic with accessible visual feedback.

## Links

- **Source Code:** https://github.com/daiq-bot/construction-engineering-tools
- **Documentation:** https://github.com/daiq-bot/construction-engineering-tools#readme
- **Live Demo (Standalone):** https://daiq-bot.github.io/construction-engineering-tools/
- **Live Demos (Academic Portfolios):** [CEM 441 Equipment Productivity](https://qichangdai.pages.dev/teaching/portfolio/#explorer) | [CE 420/520 CPM Schedule](https://qichangdai.pages.dev/teaching/engineering-planning/#explorer)
- **Latest Release:** https://github.com/daiq-bot/construction-engineering-tools/releases/latest

## Key Features

- **Equipment Productivity Explorer (CEM 441):** Computes haul-truck fleet capacity (`trucks * capacity * 60 / cycle_time`), compares fleet output against excavator capacity, identifies the limiting resource or balanced fleet state, and updates visual capacity bars with screen-reader status announcements.
- **Interactive CPM Schedule Explorer (CE 420/520):** Computes forward pass (`ES`, `EF`), backward pass (`LS`, `LF`), total float, free float, critical path(s), and delay impact across a four-activity activity-on-node SVG network, paired with guided delay presets and an interactive five-activity guided practice lab with immediate cell-by-cell feedback.

## Screenshots

![Equipment Productivity Explorer showing a balanced 3-truck fleet at 135 LCY/hour](images/equipment-productivity-explorer.png)

![Interactive CPM Schedule Explorer showing dual critical paths after adding a 2-day delay to activity Y](images/cpm-schedule-explorer.png)

## My Contributions

- Designed the engineering calculation models, instructional worked examples, and interactive feedback logic.
- Implemented the responsive HTML/CSS/SVG/JavaScript components with keyboard navigation, WCAG AA light/dark contrast, and automated Playwright regression tests.

## Development Status

Live.
