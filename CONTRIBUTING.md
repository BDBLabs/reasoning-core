# Contributing to reasoning-core

Thank you for your interest in contributing to reasoning-core! This document provides guidelines and instructions for contributing.

## 🚀 Quick Start

### Development Setup

```bash
# Clone the repository
git clone https://github.com/BDBLabs/reasoning-core.git
cd reasoning-core

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install in development mode
pip install -e ".[dev]"          # add ,web for the web layer: ".[dev,web]"

# Install pre-commit hooks
pre-commit install
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src/reasoning_core --cov-report=html

# Run specific test file
pytest tests/test_concept_extractor.py -v

# Run tests matching pattern
pytest -k "medical"
```

### Code Quality

```bash
# Format code
black src tests
isort src tests

# Lint code
flake8 src tests

# Type check
mypy src

# Run all pre-commit hooks
pre-commit run --all-files
```

## 📝 Contribution Guidelines

### Code Style

- **Python**: Follow PEP 8
- **Line length**: 120 characters (enforced by black)
- **Imports**: Sorted with isort (black-compatible profile)
- **Type hints**: Use type hints for function signatures
- **Docstrings**: Google style docstrings for all public APIs

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add a new domain plugin
fix: correct relationship detection in medical domain
docs: update API documentation for knowledge graph
test: add edge case tests for concept extraction
refactor: simplify chain builder logic
```

### Pull Requests

1. **Create a feature branch**: `git checkout -b feature/amazing-feature`
2. **Make your changes**: Write code and tests
3. **Test thoroughly**: Ensure all tests pass
4. **Commit with clear messages**: Follow commit conventions
5. **Push to your fork**: `git push origin feature/amazing-feature`
6. **Open a PR**: Use the PR template

### PR Requirements

- ✅ All tests pass
- ✅ Coverage stays at or above the gate in `pyproject.toml` (currently 65%, web layer excluded)
- ✅ Code is formatted (black, isort)
- ✅ No linting errors (flake8)
- ✅ Documentation updated (if applicable)
- ✅ CHANGELOG.md updated (for notable changes)

## 🎯 Areas for Contribution

### New Domain Plugins

The package ships Medical, Business and Meeting domains. Examples of domains that do not exist yet:

- **Legal**: Case law reasoning, precedent analysis
- **Engineering**: Technical documentation, architecture decisions
- **Education**: General pedagogy, learning patterns
- **Finance**: Investment analysis, risk assessment
- **Healthcare**: Nursing protocols, patient care workflows

**To add a domain:**

1. Create `src/reasoning_core/plugins/{domain}_domain.py`
2. Extend `BaseDomain` class
3. Implement all required methods
4. Add tests in `tests/test_{domain}_domain.py`
5. Update documentation

### Enhanced Extraction

- Improve concept extraction accuracy
- Add NER (Named Entity Recognition) integration
- Enhance relationship detection algorithms
- Better confidence scoring

### Graph Capabilities

- Visualization tools (D3.js, graphviz)
- Graph query language
- Subgraph pattern matching
- Graph similarity metrics

### Integration & Tools

- CLI tool for reasoning extraction
- Jupyter notebook extensions
- IDE plugins (VS Code, PyCharm)
- More export formats (JSON, DOT, GraphML and Cytoscape already exist; Cypher does not)

## 🧪 Testing Guidelines

### Test Structure

```python
class TestFeature:
    """Test feature description."""

    def test_basic_functionality(self):
        """Test basic use case."""
        # Arrange
        input_data = ...

        # Act
        result = function(input_data)

        # Assert
        assert result == expected

    def test_edge_case(self):
        """Test edge case."""
        with pytest.raises(ValueError):
            function(invalid_input)
```

### Test Coverage

- **Minimum**: the `fail_under` value in `pyproject.toml` (currently 65%; the web layer is excluded). Do not lower it.
- **Target**: higher for new code
- **Focus**: Edge cases, error handling, domain logic

### Test Types

1. **Unit tests**: Individual functions/methods
2. **Integration tests**: Component interactions
3. **Domain tests**: Domain-specific logic
4. **API tests**: High-level workflows

## 📚 Documentation

### Docstrings

Use Google style docstrings:

```python
def extract_concepts(text: str, domain: str = "generic") -> List[Concept]:
    """Extract concepts from text.

    Args:
        text: Input text to analyze.
        domain: Domain for specialized extraction.

    Returns:
        List of extracted Concept objects.

    Raises:
        ValueError: If text is None.

    Example:
        >>> extractor = ConceptExtractor()
        >>> concepts = extractor.extract("Medical text here")
        >>> len(concepts)
        5
    """
```

### README Updates

Update README.md when adding:
- New domains
- Major features
- Breaking changes
- New examples

## 🐛 Bug Reports

Use the bug report template and include:

- Clear description
- Reproduction steps
- Expected vs actual behavior
- Environment details
- Sample code/data (if applicable)

## 💡 Feature Requests

Use the feature request template and describe:

- Use case
- Proposed solution
- Domain impact
- Example usage

## 🤝 Code Review Process

1. **Automated checks**: CI must pass
2. **Review**: code quality and design. AI-drafted pull requests also need the
   cross-model review described in [AI_ATTRIBUTION.md](AI_ATTRIBUTION.md)
3. **Feedback**: Address comments
4. **Merge**: see the merge rule below

### Merge rule for AI-authored pull requests

1. **Clean approval: the author may merge.** The AI that authored a pull
   request may merge it itself when a **different model** has reviewed the
   **current head commit**, **approved** it, and reported **no blocking
   findings**. This applies to every kind of change, including security
   controls, CI workflows and licensing. Any push after that review needs a
   new review before merging.
2. **Blocking findings: the owner merges.** If the reviewer reports one or
   more blocking findings, the authoring AI must:
   - confirm or refute **each** blocking finding in writing on the pull
     request, giving its reasons;
   - fix the findings it confirms;
   - have a **third model**, different from both the authoring model and the
     first reviewer, review the corrections.

   After that, the pull request is **not** self-merged. Merging needs the
   repository owner's approval.
3. **No reviewer available:** the pull request stays open.

Record each reviewer, the commit it reviewed and its verdict in the PR body
(`Reviewing-Model`, `Review-Commit-SHA`, `Review-Verdict`). This rule adds to
[AI_ATTRIBUTION.md](AI_ATTRIBUTION.md); it does not replace its attribution or
review requirements.

## 📜 License

reasoning-core is **proprietary software** (see [LICENSE](LICENSE)). By contributing, you agree that your contributions become part of the project and are governed by those same proprietary terms. Because the LICENSE restricts copying, modifying, and distributing without prior written permission, coordinate with the maintainer before sending patches.

## 🙏 Recognition

Contributors are recognized in:
- CHANGELOG.md
- GitHub contributors page
- Release notes

## 📞 Getting Help

- **Discussions**: GitHub Discussions for questions
- **Issues**: GitHub Issues for bugs and features
- **Email**: bill@bageltech.net for private inquiries

---

**Thank you for contributing to reasoning-core!** 🎉
