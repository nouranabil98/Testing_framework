## Installation

### Prerequisites

- Python 3.10.18
- pip package manager
- Groq API key ([Get here](https://console.groq.com/))

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd test-generation-pipeline
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env and add your API keys
   ```

##  Configuration

Create a `.env` file in the project root:

```env
# LLM API Keys
GROQ_API_KEY=your_groq_api_key_here

```
Create input folder which contains all documents you want to process.
## Usage

### Interactive Mode

Run the pipeline in interactive mode:

```bash
python main.py
```


### Adding New Features

1. Create feature branch: `git checkout -b feature/your-feature`
2. Add your changes in appropriate modules
3. Write tests for new functionality
4. Update documentation
5. Submit pull request

### Module Guidelines

- **parsers/**: Pure parsing logic, no business logic
- **generators/**: LLM interaction only
- **processors/**: Business logic and orchestration
- **utils/**: Reusable helper functions

##  Contributing

<!-- Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add/update tests
5. Update documentation
6. Submit a pull request -->

### Pull Request Guidelines

- Keep changes focused and atomic
- Write clear commit messages
- Update README if adding features
- Ensure all tests pass
- Follow existing code style

### Code Review Process

- All PRs require at least one review
- Address review comments promptly
- Keep discussions professional and constructive

<!-- ```
print(f"Generated {result['test_cases_count']} test cases")
print(f"HTML Report: {result['html_report_file']}")
print(f"Excel Report: {result['excel_report_file']}")
``` -->


<!-- 
##  Troubleshooting

### Common Issues

**API Rate Limits**
- Increase `DELAY_BETWEEN_REQUESTS` in configuration
- Reduce batch size

**JSON Parsing Errors**
- Check debug files in output directory
- Verify prompt templates
- Review LLM responses

**Memory Issues**
- Reduce `CHUNK_SIZE` for large documents
- Process items individually instead of batch

##  License

This project is licensed under the MIT License - see the LICENSE file for details.

##  Acknowledgments

- NVIDIA for LLM API access
- Groq for fast inference
- LangChain for text processing utilities
- Unstructured for document parsing

##  Support

For issues and questions:
- Open an issue on GitHub
- Check existing documentation
- Review example code

---

**Version**: 1.0.0  
**Last Updated**: 2025-10-23
""" -->
