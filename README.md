# .github

Repository for GitHub organization configuration and templates.

## Overview

This repository contains shared GitHub workflows, issue templates, pull request templates, and organization configuration files for MindmatterSolutions.

## Getting Started

### Prerequisites

- Go 1.21 or higher
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/MindmatterSolutions/.github.git
cd .github
```

## Development

### Building

```bash
make build
```

### Running Tests

```bash
make test
```

### Code Coverage

```bash
make coverage
```

### Clean Build Artifacts

```bash
make clean
```

## Project Structure

```
.github/
├── workflows/          # GitHub Actions workflows
├── ISSUE_TEMPLATE/     # Issue templates
├── PULL_REQUEST_TEMPLATE/
├── go.mod             # Go module definition
├── go.sum             # Go dependencies
├── Makefile           # Build automation
├── LICENSE.md         # MIT License
├── README.md          # This file
└── .gitignore         # Git ignore rules
```

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see [LICENSE.md](LICENSE.md) for details.

## Support

For questions or issues, please open a GitHub issue in the [MindmatterSolutions organization](https://github.com/MindmatterSolutions).
