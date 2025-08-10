# Analytics & Sentiment Analysis

Advanced features for analyzing emoticon usage patterns, sentiment scoring, and emotional profiling.

## Sentiment Analysis System

### Sentiment Scoring Scale

The sentiment analysis uses a numerical scale from -1.0 to 1.0:

| Range | Classification | Examples |
|-------|---------------|----------|
| **0.8 to 1.0** | Very Positive | Love `(｡♥‿♥｡)`, Very Happy, Excited, Dancing Joy `┗(＾0＾)┓` |
| **0.3 to 0.7** | Positive | Smile `:)`, Happy `:D`, Wink `;)`, Hug, Kiss |
| **0.0 to 0.2** | Neutral | Neutral `:|`, Tongue `:P`, Surprised, Confused `:/` |
| **-0.2 to -0.7** | Negative | Sad `:(`, Crying, Worried, Annoyed |
| **-0.8 to -1.0** | Very Negative | Angry `>:(`, Rage `(ノ°益°)ノ`, Table Flip `(╯°□°）╯︵ ┻━┻` |

### Basic Sentiment Analysis

```python
from emoticon_fix import analyze_sentiment, get_sentiment_score, classify_sentiment

# Comprehensive analysis
text = "Having a great day :) :D!"
analysis = analyze_sentiment(text)

print(f"Sentiment: {analysis.classification}")     # "Very Positive"
print(f"Score: {analysis.average_score:.3f}")      # "0.800"
print(f"Emoticons found: {analysis.emoticon_count}") # 2
print(f"Emotions: {analysis.emotions_found}")      # ['Smile', 'Laugh']

# Quick sentiment score
score = get_sentiment_score("Happy :) but sad :(")
print(f"Overall score: {score:.3f}")  # 0.05 (slightly positive)

# Quick classification
classification = classify_sentiment("Love this (｡♥‿♥｡) so much!")
print(classification)  # "Very Positive"
```

### Advanced Sentiment Features

```python
from emoticon_fix import analyze_sentiment, extract_emotions

# Extract individual emotions with scores
text = "Mixed feelings :) but also :( about this"
emotions = extract_emotions(text)

for emoticon, emotion, score in emotions:
    print(f"'{emoticon}' → {emotion} (score: {score:.3f})")
# Output:
# ':)' → Smile (score: 0.600)
# ':(' → Sad (score: -0.600)

# Detailed analysis with summary
analysis = analyze_sentiment(text)
print(analysis.summary())
# Provides formatted summary of all sentiment metrics
```

## Emoticon Statistics

### Basic Statistics

```python
from emoticon_fix import get_emoticon_statistics

text = "Happy :) very :) extremely :D and sometimes sad :("
stats = get_emoticon_statistics(text)

# Basic counts
print(f"Total emoticons: {stats.total_emoticons}")        # 4
print(f"Unique emoticons: {stats.unique_emoticons}")      # 3
print(f"Dominant emotion: {stats.dominant_emotion}")      # "Smile"

# Sentiment metrics
print(f"Average sentiment: {stats.average_sentiment:.3f}") # 0.525
print(f"Emoticon density: {stats.get_emoticon_density():.1f}%") # per 100 chars

# Frequency analysis
print("Top emoticons:", stats.get_top_emoticons(3))
print("Top emotions:", stats.get_top_emotions(3))
```

### Detailed Statistics Properties

```python
# Access detailed information
print(f"Emoticon positions: {stats.emoticon_positions}")
print(f"Sentiment distribution: {stats.sentiment_distribution}")
print(f"Emoticon frequency: {stats.emoticon_frequency}")
print(f"Emotion frequency: {stats.emotion_frequency}")
print(f"Analysis timestamp: {stats.analysis_timestamp}")
```

### EmoticonStats Methods

| Method | Description | Returns |
|--------|-------------|---------|
| `get_emoticon_density()` | Emoticons per 100 characters | `float` |
| `get_top_emoticons(n)` | Top N most frequent emoticons | `list` |
| `get_top_emotions(n)` | Top N most frequent emotions | `list` |
| `to_dict()` | Export as dictionary | `dict` |

## Emotion Profiling

### Creating Emotion Profiles

Create comprehensive emotion profiles for users or text collections:

```python
from emoticon_fix import create_emotion_profile

# Analyze multiple texts from a user
texts = [
    "Having a great day :) :D",
    "Feeling sad today :(",
    "Mixed emotions :) but also :/ sometimes",
    "Super excited! :D :D (｡♥‿♥｡)"
]

profile = create_emotion_profile(texts, "User Analysis")

print(f"Profile name: {profile.name}")
print(f"Texts analyzed: {profile.texts_analyzed}")
print(f"Total emoticons: {profile.total_emoticons}")
print(f"Overall sentiment: {profile.get_overall_sentiment():.3f}")
print(f"Emotion diversity: {profile.get_emotion_diversity():.3f}")
print(f"Sentiment consistency: {profile.get_sentiment_consistency():.3f}")
```

### Profile Analysis Methods

| Method | Description | Range |
|--------|-------------|-------|
| `get_overall_sentiment()` | Average sentiment across all texts | -1.0 to 1.0 |
| `get_emotion_diversity()` | Variety of emotions used | 0.0 to 1.0 |
| `get_sentiment_consistency()` | Emotional stability | 0.0 to 1.0 |
| `get_dominant_emotions(n)` | Top N emotions across all texts | list |

### Custom Profile Building

```python
from emoticon_fix import EmoticonProfile

# Build profile incrementally
profile = EmoticonProfile("Custom Analysis")
profile.add_text("First text :)", "text_1")
profile.add_text("Second text :(", "text_2") 
profile.add_text("Third text :D", "text_3")

# Analyze results
print(f"Emotion diversity: {profile.get_emotion_diversity():.3f}")
print(f"Sentiment consistency: {profile.get_sentiment_consistency():.3f}")
```

## Profile Comparison

Compare emotion patterns between different users or groups:

```python
from emoticon_fix import create_emotion_profile, compare_emotion_profiles

# Create profiles for different user types
happy_user = create_emotion_profile([
    "Great day :D", "So happy :)", "Love this! (｡♥‿♥｡)"
], "Happy User")

sad_user = create_emotion_profile([
    "Feeling down :(", "Bad day :(", "Not good :("
], "Sad User")

mixed_user = create_emotion_profile([
    "Happy :) but worried :(", "Good :) and bad :(", "Mixed :/ feelings :)"
], "Mixed User")

# Compare all profiles
comparison = compare_emotion_profiles([happy_user, sad_user, mixed_user])

print(f"Profiles compared: {comparison['profiles_compared']}")
print(f"Sentiment range: {comparison['overall_comparison']['sentiment_range']}")
print(f"Diversity range: {comparison['overall_comparison']['diversity_range']}")

# Individual summaries
for profile in comparison['profile_summaries']:
    print(f"{profile['name']}: sentiment={profile['overall_sentiment']:.3f}")
```

### Comparison Output Structure

```python
{
    'profiles_compared': 3,
    'overall_comparison': {
        'sentiment_range': {'min': -0.6, 'max': 0.8, 'spread': 1.4},
        'diversity_range': {'min': 0.2, 'max': 0.9, 'spread': 0.7}
    },
    'profile_summaries': [
        {
            'name': 'Happy User',
            'overall_sentiment': 0.8,
            'emotion_diversity': 0.7,
            'sentiment_consistency': 0.9
        },
        # ... more profiles
    ]
}
```

## Trend Analysis

Analyze emoticon trends across multiple texts or time periods:

```python
from emoticon_fix import get_emoticon_trends

# Weekly emotional journey
weekly_posts = [
    "Week 1: Starting new job :) excited!",
    "Week 2: Learning lots :D challenging but fun!",
    "Week 3: Feeling overwhelmed :( too much work",
    "Week 4: Getting better :) finding my rhythm",
    "Week 5: Confident now :D loving the work!"
]

week_labels = [f"Week {i+1}" for i in range(len(weekly_posts))]
trends = get_emoticon_trends(weekly_posts, week_labels)

print(f"Total texts analyzed: {trends['total_texts']}")
print(f"Sentiment trend: {trends['trend_summary']['sentiment_trend']}")
print(f"Average sentiment: {trends['trend_summary']['average_sentiment_across_texts']}")
print(f"Most common emotions: {trends['trend_summary']['most_common_emotions']}")
```

### Trend Analysis Output

```python
{
    'total_texts': 5,
    'trend_summary': {
        'sentiment_trend': [0.6, 0.8, -0.6, 0.6, 0.8],  # Sentiment per text
        'average_sentiment_across_texts': 0.44,
        'most_common_emotions': ['Smile', 'Laugh', 'Sad'],
        'sentiment_volatility': 0.52  # How much sentiment varies
    },
    'detailed_analysis': [
        # Per-text statistics...
    ]
}
```

## Data Export

Export analysis results for further processing:

```python
from emoticon_fix import export_analysis, get_emoticon_statistics, create_emotion_profile

# Export statistics
text = "Happy :) day with multiple :D emoticons!"
stats = get_emoticon_statistics(text)

# Export to JSON (default)
json_file = export_analysis(stats, format="json", filename="stats.json")
print(f"Exported to: {json_file}")

# Export to CSV
csv_file = export_analysis(stats, format="csv", filename="stats.csv")
print(f"Exported to: {csv_file}")

# Auto-generate filename with timestamp
auto_file = export_analysis(stats)  # Creates: emoticon_analysis_YYYYMMDD_HHMMSS.json
```

### JSON Export Format

```json
{
  "total_emoticons": 3,
  "unique_emoticons": 2,
  "emoticon_density": 12.5,
  "emoticon_frequency": {":)": 2, ":D": 1},
  "emotion_frequency": {"Smile": 2, "Laugh": 1},
  "sentiment_distribution": {"positive": 3, "negative": 0, "neutral": 0},
  "average_sentiment": 0.8,
  "dominant_emotion": "Smile",
  "analysis_timestamp": "2024-01-15T10:30:00Z",
  "metadata": {
    "text_length": 45,
    "analysis_version": "0.3.0"
  }
}
```

### CSV Export Format

Structured tabular format with columns:
- `emoticon`: The emoticon character(s)
- `emotion`: Semantic meaning
- `count`: Frequency in text
- `sentiment_score`: Numerical sentiment
- `positions`: Where found in text

Compatible with Excel, Google Sheets, and data analysis tools.

## Batch Processing

Analyze multiple texts efficiently:

```python
from emoticon_fix import batch_analyze

# Multiple text analysis
texts = [
    "Customer feedback: Great product :D",
    "Another review: Okay service :/", 
    "Third review: Love it! (｡♥‿♥｡)"
]

# Batch sentiment analysis
results = batch_analyze(texts)

for i, analysis in enumerate(results):
    print(f"Text {i+1}: {analysis.classification} ({analysis.average_score:.3f})")

# Batch statistics
from emoticon_fix import batch_statistics

stats_list = batch_statistics(texts)
for i, stats in enumerate(stats_list):
    print(f"Text {i+1}: {stats.total_emoticons} emoticons, {stats.dominant_emotion}")
```

## Performance Tips

1. **Use batch functions** for multiple texts
2. **Cache profiles** for repeated analysis
3. **Export results** for further processing
4. **Consider text preprocessing** for large datasets

## Next Steps

- **[Text Processing Pipeline](Text-Processing-Pipeline)** - Combine analytics with text processing
- **[Examples & Use Cases](Examples-and-Use-Cases)** - Real-world applications
- **[User Guide](User-Guide)** - Basic function documentation
