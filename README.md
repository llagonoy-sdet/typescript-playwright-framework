# TypeScript + Playwright UI Framework

A scalable end-to-end UI testing framework built with TypeScript and Playwright, utilizing the Page Object Model (POM) design pattern.

## 🏗️ Architecture
- **`pages/`**: Page Object classes encapsulating locators and page interactions.
- **`tests/`**: Spec files containing the actual test logic and assertions.
- **GitHub Actions**: CI pipeline configured to run tests on every push.

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- npm

### Installation
1. Clone the repo: `git clone https://github.com/llagonoy-sdet/typescript-playwright-framework.git`
2. Install dependencies: `npm install`
3. Install browsers: `npx playwright install`

### Running Tests
- Run all tests headless: `npx playwright test`
- Run in UI mode: `npx playwright test --ui`
- View last HTML report: `npx playwright show-report`

## 🧪 Test Coverage
- **SauceDemo Login**: Validates successful authentication using the Page Object Model.