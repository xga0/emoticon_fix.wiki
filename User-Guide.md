# User Guide

Complete guide to installing and using all features of Emoticon Fix.

## Installation

### Basic Installation
```bash
pip install emoticon-fix
```

### Development Installation
For contributing or accessing development features:
```bash
# Clone the repository
git clone https://github.com/xga0/emoticon_fix.git
cd emoticon_fix

# Install in development mode
pip install -e ".[dev]"
```

### Requirements
- **Python 3.7+**
- No external dependencies for core functionality
- Optional dependencies for advanced features (automatically installed)

## Core Functions

### `emoticon_fix(text)`

Transform emoticons and kaomoji into their semantic meanings.

**Parameters:**
- `text` (str): Input text containing emoticons

**Returns:**
- `str`: Text with emoticons replaced by their meanings

**Example:**
```python
from emoticon_fix import emoticon_fix

text = 'Hello :) World :D and (｡♥‿♥｡) everyone!'
result = emoticon_fix(text)
print(result)
# Output: 'Hello Smile World Laugh and In Love everyone!'
```

### `remove_emoticons(text)`

Remove emoticons and kaomoji completely from text.

**Parameters:**
- `text` (str): Input text containing emoticons

**Returns:**
- `str`: Text with emoticons removed

**Example:**
```python
from emoticon_fix import remove_emoticons

text = 'This message :D contains (｡♥‿♥｡) emoticons!'
result = remove_emoticons(text)
print(result)
# Output: 'This message contains emoticons!'
```

### `replace_emoticons(text, tag_format)`

Replace emoticons with custom formatted tags (useful for NER/ML pipelines).

**Parameters:**
- `text` (str): Input text containing emoticons
- `tag_format` (str, optional): Format string for tags. Default: `"__EMO_{tag}__"`
  - Use `{tag}` as placeholder for the emotion name

**Returns:**
- `str`: Text with emoticons replaced by formatted tags

**Examples:**
```python
from emoticon_fix import replace_emoticons

# Default format
text = 'Happy customers :) return!'
result = replace_emoticons(text)
print(result)
# Output: 'Happy customers __EMO_Smile__ return!'

# Custom format
text = 'Great product :D but slow shipping :('
result = replace_emoticons(text, tag_format="<EMOTION type='{tag}'>")
print(result)
# Output: 'Great product <EMOTION type='Laugh'> but slow shipping <EMOTION type='Sad'>'

# XML-style tags
result = replace_emoticons(text, tag_format="[EMOTION:{tag}]")
print(result)
# Output: 'Great product [EMOTION:Laugh] but slow shipping [EMOTION:Sad]'
```

## Sentiment Analysis Functions

### `analyze_sentiment(text)`

Perform comprehensive sentiment analysis on text containing emoticons.

**Parameters:**
- `text` (str): Input text to analyze

**Returns:**
- `SentimentAnalysis` object with properties:
  - `classification`: String classification (Very Positive, Positive, Neutral, Negative, Very Negative)
  - `average_score`: Numerical score (-1.0 to 1.0)
  - `emoticon_count`: Number of emoticons found
  - `emotions_found`: List of emotions detected

**Example:**
```python
from emoticon_fix import analyze_sentiment

text = "Having a great day :) :D!"
analysis = analyze_sentiment(text)

print(f"Classification: {analysis.classification}")  # "Very Positive"
print(f"Score: {analysis.average_score:.3f}")        # "0.800"
print(f"Emoticons: {analysis.emoticon_count}")       # 2
print(f"Emotions: {analysis.emotions_found}")        # ['Smile', 'Laugh']
```

### `get_sentiment_score(text)`

Get just the numerical sentiment score.

**Parameters:**
- `text` (str): Input text to analyze

**Returns:**
- `float`: Sentiment score (-1.0 to 1.0)

**Example:**
```python
from emoticon_fix import get_sentiment_score

score = get_sentiment_score("Happy :) but sad :(")
print(score)  # 0.05 (slightly positive)
```

### `classify_sentiment(text)`

Get just the sentiment classification.

**Parameters:**
- `text` (str): Input text to analyze

**Returns:**
- `str`: Sentiment classification

**Example:**
```python
from emoticon_fix import classify_sentiment

classification = classify_sentiment("Love this (｡♥‿♥｡) so much!")
print(classification)  # "Very Positive"
```

### `extract_emotions(text)`

Extract individual emoticons with their emotions and scores.

**Parameters:**
- `text` (str): Input text to analyze

**Returns:**
- `list`: List of tuples (emoticon, emotion, score)

**Example:**
```python
from emoticon_fix import extract_emotions

emotions = extract_emotions("Happy :) but worried :(")
for emoticon, emotion, score in emotions:
    print(f"'{emoticon}' → {emotion} (score: {score:.3f})")
# Output:
# ':)' → Smile (score: 0.600)
# ':(' → Sad (score: -0.600)
```

### `batch_analyze(texts)`

Analyze multiple texts efficiently.

**Parameters:**
- `texts` (list): List of text strings to analyze

**Returns:**
- `list`: List of SentimentAnalysis objects

**Example:**
```python
from emoticon_fix import batch_analyze

texts = ["Happy :)", "Sad :(", "Excited :D"]
results = batch_analyze(texts)

for i, analysis in enumerate(results):
    print(f"Text {i+1}: {analysis.classification} ({analysis.average_score:.3f})")
```

## Statistics and Analytics

### `get_emoticon_statistics(text)`

Get comprehensive statistics about emoticon usage in text.

**Parameters:**
- `text` (str): Input text to analyze

**Returns:**
- `EmoticonStats` object with properties and methods

**Example:**
```python
from emoticon_fix import get_emoticon_statistics

text = "Happy :) very :) extremely :D and sometimes sad :("
stats = get_emoticon_statistics(text)

print(f"Total emoticons: {stats.total_emoticons}")          # 4
print(f"Unique emoticons: {stats.unique_emoticons}")        # 3
print(f"Dominant emotion: {stats.dominant_emotion}")        # "Smile"
print(f"Average sentiment: {stats.average_sentiment:.3f}")  # 0.525
print(f"Density: {stats.get_emoticon_density():.1f}%")      # per 100 chars

# Get top rankings
print("Top emoticons:", stats.get_top_emoticons(3))
print("Top emotions:", stats.get_top_emotions(3))
```

### EmoticonStats Properties

- `total_emoticons`: Total count of emoticons
- `unique_emoticons`: Count of unique emoticons
- `emoticon_frequency`: Dictionary of emoticon counts
- `emotion_frequency`: Dictionary of emotion counts
- `sentiment_distribution`: Count by sentiment category
- `average_sentiment`: Average sentiment score
- `dominant_emotion`: Most frequent emotion
- `emoticon_positions`: List of emoticon positions in text
- `analysis_timestamp`: When analysis was performed

### EmoticonStats Methods

- `get_emoticon_density()`: Emoticons per 100 characters
- `get_top_emoticons(n)`: Top N most frequent emoticons
- `get_top_emotions(n)`: Top N most frequent emotions

## Error Handling

### Common Issues

**Empty or None Input:**
```python
from emoticon_fix import emoticon_fix

result = emoticon_fix("")     # Returns ""
result = emoticon_fix(None)   # Returns ""
```

**No Emoticons Found:**
```python
text = "Regular text with no emoticons"
result = emoticon_fix(text)   # Returns original text unchanged
```

**Invalid Tag Format:**
```python
from emoticon_fix import replace_emoticons

# Missing {tag} placeholder
try:
    result = replace_emoticons("Happy :)", "EMOTION")  # Will use default format
except ValueError as e:
    print(f"Warning: {e}")
```

### Best Practices

1. **Check for empty input** before processing large batches
2. **Use appropriate functions** for your use case:
   - `emoticon_fix()` for semantic meaning preservation
   - `remove_emoticons()` for clean text extraction
   - `replace_emoticons()` for NER/ML pipeline compatibility
3. **Consider performance** for large datasets - use batch functions when available
4. **Validate tag formats** when using custom formats for `replace_emoticons()`

## Performance Considerations

- **Core functions** are optimized for speed with regex compilation
- **Batch processing** is more efficient than individual calls for large datasets
- **Caching** is available in pipeline features for repeated processing
- **Memory usage** scales linearly with text length

## Supported Python Versions

- **Python 3.7+** (recommended)
- **Python 3.8+** for full feature compatibility
- **Python 3.9+** for optimal performance

## Next Steps

- **[Analytics & Sentiment Analysis](Analytics-and-Sentiment-Analysis)** - Advanced analytics features
- **[Text Processing Pipeline](Text-Processing-Pipeline)** - Configurable workflows
- **[Examples & Use Cases](Examples-and-Use-Cases)** - Real-world applications
