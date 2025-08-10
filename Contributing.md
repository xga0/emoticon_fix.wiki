# Contributing

We welcome contributions to Emoticon Fix! This guide will help you get started with contributing to the project.

## Getting Started

### Fork and Clone

1. **Fork the repository** on GitHub
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/emoticon_fix.git
   cd emoticon_fix
   ```

3. **Add upstream remote**:
   ```bash
   git remote add upstream https://github.com/xga0/emoticon_fix.git
   ```

### Development Setup

1. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install development dependencies**:
   ```bash
   pip install -e ".[dev]"
   ```

3. **Verify installation**:
   ```bash
   python -c "import emoticon_fix; print('Setup successful!')"
   ```

## Development Workflow

### Creating a Feature Branch

```bash
# Update your main branch
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/amazing-feature
```

### Making Changes

1. **Write your code** following the project's coding standards
2. **Add tests** for new functionality
3. **Update documentation** if needed
4. **Test your changes** thoroughly

### Testing

#### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=emoticon_fix

# Run specific test file
pytest test_emoticon_fix/test_cases.py

# Run with verbose output
pytest -v
```

#### Writing Tests

Place tests in the `test_emoticon_fix/` directory:

```python
# test_emoticon_fix/test_new_feature.py
import pytest
from emoticon_fix import emoticon_fix

def test_new_emoticon():
    """Test handling of new emoticon."""
    text = "Happy :) with new feature"
    result = emoticon_fix(text)
    assert result == "Happy Smile with new feature"

def test_edge_case():
    """Test edge case handling."""
    text = ""
    result = emoticon_fix(text)
    assert result == ""
```

#### Test Guidelines

- **Write clear test names** that describe what is being tested
- **Test both positive and negative cases**
- **Include edge cases** (empty strings, None values, etc.)
- **Use meaningful assertions** with descriptive error messages
- **Follow AAA pattern**: Arrange, Act, Assert

### Code Style

#### Python Code Standards

- **Follow PEP 8** style guidelines
- **Use meaningful variable names**
- **Write clear docstrings** for functions and classes
- **Keep functions focused** and single-purpose
- **Use type hints** where appropriate

#### Example Code Style

```python
def emoticon_fix(text: str) -> str:
    """
    Transform emoticons in text to their semantic meanings.
    
    Args:
        text (str): Input text containing emoticons
        
    Returns:
        str: Text with emoticons replaced by their meanings
        
    Example:
        >>> emoticon_fix("Hello :) world")
        'Hello Smile world'
    """
    if not text:
        return ""
    
    # Implementation here
    return processed_text
```

#### Documentation Standards

- **Use clear, concise language**
- **Include code examples** in docstrings
- **Document parameters and return values**
- **Add usage examples** for complex features

### Submitting Changes

#### Commit Messages

Write clear, descriptive commit messages:

```bash
# Good commit messages
git commit -m "Add support for new kaomoji emoticons"
git commit -m "Fix: Handle edge case with empty input"
git commit -m "Docs: Update README with new examples"

# Bad commit messages
git commit -m "Fix bug"
git commit -m "Update code"
git commit -m "Changes"
```

#### Push and Pull Request

```bash
# Push your changes
git push origin feature/amazing-feature

# Create pull request on GitHub
# Include description of changes and testing performed
```

## Types of Contributions

### Bug Reports

When reporting bugs, please include:

- **Clear description** of the issue
- **Steps to reproduce** the bug
- **Expected vs actual behavior**
- **Environment details** (Python version, OS, etc.)
- **Minimal code example** that demonstrates the issue

#### Bug Report Template

```markdown
**Bug Description**
Brief description of what went wrong.

**Steps to Reproduce**
1. Install emoticon_fix
2. Run this code: `emoticon_fix("text :)")`
3. See error

**Expected Behavior**
What you expected to happen.

**Actual Behavior**  
What actually happened.

**Environment**
- Python version: 3.8.10
- emoticon_fix version: 0.3.0
- OS: Ubuntu 20.04

**Code Example**
```python
from emoticon_fix import emoticon_fix
result = emoticon_fix("problematic :) text")
```
```

### Feature Requests

For new features, please:

- **Check existing issues** to avoid duplicates
- **Describe the use case** and why it's needed
- **Provide examples** of how it would work
- **Consider backward compatibility**

#### Feature Request Template

```markdown
**Feature Description**
Clear description of the proposed feature.

**Use Case**
Why is this feature needed? What problem does it solve?

**Proposed API**
```python
# Example of how the feature would be used
from emoticon_fix import new_feature
result = new_feature("example usage")
```

**Alternatives Considered**
What alternatives have you considered?

**Additional Context**
Any other context about the feature request.
```

### Documentation Improvements

Documentation contributions are highly valued:

- **Fix typos and grammar**
- **Add missing examples**
- **Improve clarity** of explanations
- **Add new tutorials** or guides
- **Update outdated information**

### Adding New Emoticons

To add support for new emoticons:

1. **Research the emoticon** - verify its meaning and usage
2. **Add to the mapping** in the appropriate module
3. **Write tests** to verify the emoticon is handled correctly
4. **Update documentation** if needed

#### Example: Adding New Emoticon

```python
# In emoticon_fix/emoticon_fix.py
EMOTICON_MAPPINGS = {
    # Existing emoticons...
    
    # New emoticon
    '(>_<)': 'Frustrated',
    '\\o/': 'Celebration',
}

# In test_emoticon_fix/test_cases.py
def test_new_emoticons():
    """Test newly added emoticons."""
    assert emoticon_fix("I'm (>_<) with this") == "I'm Frustrated with this"
    assert emoticon_fix("Success \\o/ achieved") == "Success Celebration achieved"
```

## Code Review Process

### What We Look For

- **Correctness**: Does the code work as intended?
- **Testing**: Are there adequate tests?
- **Documentation**: Is the code well-documented?
- **Style**: Does it follow project conventions?
- **Performance**: Is it reasonably efficient?
- **Backward compatibility**: Does it break existing functionality?

### Review Guidelines

#### For Contributors

- **Be responsive** to feedback
- **Ask questions** if feedback is unclear
- **Make requested changes** promptly
- **Be open to suggestions**

#### For Reviewers

- **Be constructive** in feedback
- **Explain the reasoning** behind suggestions
- **Focus on the code**, not the person
- **Acknowledge good practices**

## Release Process

### Version Numbering

We follow [Semantic Versioning](https://semver.org/):

- **MAJOR** version for incompatible API changes
- **MINOR** version for backward-compatible functionality additions
- **PATCH** version for backward-compatible bug fixes

### Release Checklist

1. **Update version numbers** in relevant files
2. **Update CHANGELOG.md** with new features and fixes
3. **Run full test suite** and ensure all tests pass
4. **Update documentation** as needed
5. **Create release tag** and GitHub release
6. **Publish to PyPI**

## Community Guidelines

### Code of Conduct

- **Be respectful** and inclusive
- **Welcome newcomers** and help them get started
- **Give constructive feedback**
- **Focus on the code and ideas**, not the person
- **Be patient** with questions and learning

### Communication

- **Use GitHub issues** for bug reports and feature requests
- **Use pull requests** for code contributions
- **Be clear and specific** in communications
- **Search existing issues** before creating new ones

## Getting Help

### Resources

- **[User Guide](User-Guide)** - Complete usage documentation
- **[Examples](Examples-and-Use-Cases)** - Practical examples
- **[GitHub Issues](https://github.com/xga0/emoticon_fix/issues)** - Report bugs or request features

### Questions

If you have questions about contributing:

1. **Check existing documentation** first
2. **Search GitHub issues** for similar questions
3. **Create a new issue** with the "question" label
4. **Be specific** about what you need help with

## Recognition

Contributors are recognized in:

- **GitHub contributors page**
- **CHANGELOG.md** for significant contributions
- **Documentation** for major feature additions

Thank you for contributing to Emoticon Fix! Your contributions help make text processing better for everyone.
