# Move-Snap

**MoveSnap - Ride & Haul Marketplace**

A modern marketplace platform for ride and haul services.

## Getting Started

### Prerequisites
- Node.js (16.x or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/truckkbuddy-cpu/Move-Snap.git
cd Move-Snap

# Install dependencies
npm install
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage report
npm run test:coverage
```

## Project Structure

```
Move-Snap/
├── src/
│   ├── utils/
│   │   ├── calculator.js
│   │   └── calculator.test.js
│   └── index.js
├── .github/
│   └── workflows/
│       └── test.yml
├── package.json
├── jest.config.js
└── README.md
```

## GitHub Actions CI/CD

This project includes automated testing via GitHub Actions. Tests run automatically on:
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

Tests are executed across Node.js versions: 16.x, 18.x, and 20.x

## Test Coverage

Code coverage is tracked and reported to Codecov. View the latest coverage report in the Actions tab.

## Contributing

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Write tests for your feature
3. Implement the feature
4. Ensure all tests pass: `npm test`
5. Submit a pull request

## License

MIT
