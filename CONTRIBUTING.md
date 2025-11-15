# Contributing to Imperial Studio CMS

Thank you for your interest in contributing to Imperial Studio CMS! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

This project adheres to a Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## How to Contribute

### Reporting Bugs

Before creating bug reports, please check the issue list as you might find out that you don't need to create one. When you are creating a bug report, please include as many details as possible:

- **Use a clear and descriptive title**
- **Describe the exact steps which reproduce the problem**
- **Provide specific examples to demonstrate the steps**
- **Describe the behavior you observed after following the steps**
- **Explain which behavior you expected to see instead and why**
- **Include screenshots and animated GIFs if possible**
- **Include your environment details** (OS, Node version, browser, etc.)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, please include:

- **Use a clear and descriptive title**
- **Provide a step-by-step description of the suggested enhancement**
- **Provide specific examples to demonstrate the steps**
- **Describe the current behavior and expected behavior**
- **Explain why this enhancement would be useful**

### Pull Requests

- Fill in the required template
- Follow the JavaScript/TypeScript styleguides
- Include appropriate test cases
- Update documentation as needed
- End all files with a newline

## Development Setup

### Prerequisites

- Node.js 18 or higher
- pnpm 8 or higher
- MySQL 8.0+ or TiDB
- Git

### Local Development

1. Fork the repository and clone your fork:
```bash
git clone https://github.com/your-username/imperial-studio-cms.git
cd imperial-studio-cms
```

2. Add the original repository as upstream:
```bash
git remote add upstream https://github.com/original-owner/imperial-studio-cms.git
```

3. Install dependencies:
```bash
pnpm install
```

4. Create a `.env.local` file with your configuration:
```bash
cp .env.example .env.local
```

5. Set up the database:
```bash
pnpm db:push
```

6. Start the development server:
```bash
pnpm dev
```

## Styleguides

### Git Commit Messages

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line
- Consider starting the commit message with an applicable emoji:
  - 🎨 when improving the format/structure of the code
  - 🐛 when fixing a bug
  - ✨ when adding a new feature
  - 📚 when writing docs
  - 🚀 when improving performance
  - ✅ when adding tests
  - 🔧 when updating configuration files

### TypeScript/JavaScript Style Guide

- Use TypeScript for all new code
- Follow the existing code style
- Use meaningful variable and function names
- Add JSDoc comments for public functions and complex logic
- Keep functions small and focused
- Use const by default, let when needed, avoid var

Example:
```typescript
/**
 * Calculates the total price including tax
 * @param basePrice - The base price before tax
 * @param taxRate - The tax rate as a decimal (e.g., 0.1 for 10%)
 * @returns The total price including tax
 */
export function calculateTotalPrice(basePrice: number, taxRate: number): number {
  return basePrice * (1 + taxRate);
}
```

### React Component Style Guide

- Use functional components with hooks
- Keep components small and focused
- Use TypeScript interfaces for props
- Add PropTypes or TypeScript for type checking
- Use descriptive component names

Example:
```typescript
interface BookingCardProps {
  bookingId: number;
  clientName: string;
  bookingDate: Date;
  onCancel?: () => void;
}

export function BookingCard({
  bookingId,
  clientName,
  bookingDate,
  onCancel,
}: BookingCardProps) {
  return (
    <div className="p-4 border rounded-lg">
      <h3 className="font-bold">{clientName}</h3>
      <p className="text-sm text-gray-600">
        {bookingDate.toLocaleDateString()}
      </p>
      {onCancel && (
        <button onClick={onCancel} className="text-red-600">
          Cancel
        </button>
      )}
    </div>
  );
}
```

### Database Changes

When modifying the database schema:

1. Update `drizzle/schema.ts` with your changes
2. Run `pnpm db:push` to generate migrations
3. Test the migration thoroughly
4. Document the changes in your PR

### Testing

- Write tests for new features
- Ensure all tests pass before submitting a PR
- Aim for at least 80% code coverage for new code
- Use meaningful test descriptions

## Pull Request Process

1. Update the README.md with details of changes to the interface, if applicable
2. Update the CHANGELOG.md with notes on your changes
3. Increase version numbers following [Semantic Versioning](https://semver.org/)
4. Ensure all tests pass: `pnpm test`
5. Ensure code quality: `pnpm lint`
6. Create a clear and descriptive PR title
7. Link related issues in the PR description
8. Request review from maintainers

## Review Process

- At least one maintainer review is required
- All CI checks must pass
- Code coverage should not decrease
- Documentation must be updated

## Additional Notes

### Issue and Pull Request Labels

- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Improvements or additions to documentation
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention is needed
- `question` - Further information is requested
- `wontfix` - This will not be worked on

### Project Structure

When adding new features, follow the existing project structure:

```
client/src/
├── pages/          # Page-level components
├── components/     # Reusable components
├── hooks/          # Custom React hooks
├── contexts/       # React contexts
└── lib/            # Utilities and helpers

server/
├── routers.ts      # tRPC procedure definitions
├── db.ts           # Database helpers
└── _core/          # Core infrastructure
```

## Questions?

Feel free to open an issue with the `question` label or reach out to the maintainers.

## License

By contributing to Imperial Studio CMS, you agree that your contributions will be licensed under its MIT License.

Thank you for contributing! 🎉
