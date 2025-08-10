# Text Processing Pipeline

The text preprocessing pipeline feature allows you to chain multiple emoticon processing operations together in a configurable, reusable workflow. Perfect for NLP workflows requiring consistent text preprocessing.

## Pipeline Concept

Instead of calling multiple functions separately:
```python
# Manual approach
text = "Hello   world!!!   :)   Great   day   :D"
text = clean_whitespace(text)
text = remove_extra_punctuation(text) 
text = emoticon_fix(text)
sentiment = analyze_sentiment(text)
```

Use a pipeline for consistent, reusable processing:
```python
# Pipeline approach
from emoticon_fix import TextPreprocessingPipeline

pipeline = (TextPreprocessingPipeline("MyPipeline")
           .add_text_cleaning(normalize_whitespace=True, remove_extra_punctuation=True)
           .add_emoticon_fix()
           .add_sentiment_analysis())

result = pipeline.process(text)
```

## Basic Pipeline Usage

### Creating a Pipeline

```python
from emoticon_fix import TextPreprocessingPipeline

# Create a named pipeline
pipeline = TextPreprocessingPipeline("MyCustomPipeline")

# Add processing steps
pipeline.add_text_cleaning(normalize_whitespace=True, remove_extra_punctuation=True)
pipeline.add_emoticon_fix()
pipeline.add_sentiment_analysis()

# Or chain methods together
pipeline = (TextPreprocessingPipeline("ChainedPipeline")
           .add_text_cleaning()
           .add_emoticon_fix()
           .add_sentiment_analysis())
```

### Processing Text

```python
# Basic processing
text = "Hello   world!!!   :)   Great   day   :D"
result = pipeline.process(text)
print(result)  # "Hello world! Smile Great day Laugh"

# Processing with metadata
result, metadata = pipeline.process(text, collect_metadata=True)
print(f"Processed: {result}")
print(f"Pipeline: {metadata['pipeline']}")
print(f"Steps executed: {len(metadata['steps'])}")
```

## Built-in Pipeline Steps

### Text Cleaning Step

Normalize whitespace and punctuation:

```python
pipeline = TextPreprocessingPipeline("Cleaning")
pipeline.add_text_cleaning(
    normalize_whitespace=True,     # Replace multiple spaces with single
    remove_extra_punctuation=True  # Replace repeated punctuation with single
)

text = "Text   with!!!   extra   spaces???"
result = pipeline.process(text)
print(result)  # "Text with! extra spaces?"
```

**Parameters:**
- `normalize_whitespace` (bool): Replace multiple whitespace with single space
- `remove_extra_punctuation` (bool): Replace repeated punctuation with single occurrence

### Emoticon Processing Steps

```python
# Convert emoticons to text
pipeline = TextPreprocessingPipeline("Fix").add_emoticon_fix()

# Remove emoticons completely  
pipeline = TextPreprocessingPipeline("Remove").add_remove_emoticons()

# Replace with custom tags
pipeline = TextPreprocessingPipeline("Tag").add_replace_emoticons("__EMO_{tag}__")

# Analyze sentiment (doesn't modify text, stores in context)
pipeline = TextPreprocessingPipeline("Analysis").add_sentiment_analysis()
```

**Emoticon Step Options:**
- `add_emoticon_fix()`: Convert to semantic meanings
- `add_remove_emoticons()`: Remove completely
- `add_replace_emoticons(tag_format)`: Replace with custom tags
- `add_sentiment_analysis()`: Analyze and store sentiment (no text modification)

### Custom Steps

Create your own processing steps:

```python
def uppercase_transform(text, prefix=""):
    """Custom step to uppercase text with optional prefix"""
    return prefix + text.upper()

def remove_hashtags(text):
    """Custom step to remove hashtags"""
    import re
    return re.sub(r'#\w+', '', text)

# Add custom steps to pipeline
pipeline = (TextPreprocessingPipeline("Custom")
           .add_custom_step("uppercase", uppercase_transform, prefix=">>> ")
           .add_custom_step("hashtag_removal", remove_hashtags))

result = pipeline.process("hello world #hashtag")
print(result)  # ">>> HELLO WORLD "
```

**Custom Step Parameters:**
- `name` (str): Unique name for the step
- `function` (callable): Function to apply to text
- `**kwargs`: Additional keyword arguments passed to function

## Prebuilt Pipelines

### Standard Pipeline

General-purpose pipeline for most use cases:

```python
from emoticon_fix import create_standard_pipeline

# Creates: text_cleaning -> emoticon_fix -> sentiment_analysis
pipeline = create_standard_pipeline("StandardProcessing")

text = "Great   day!!!  :D   with   friends  :)"
result = pipeline.process(text)
print(result)  # "Great day! Laugh with friends Smile"
```

### NER Pipeline  

Optimized for Named Entity Recognition tasks:

```python
from emoticon_fix import create_ner_pipeline

# Creates: text_cleaning -> replace_emoticons -> sentiment_analysis
pipeline = create_ner_pipeline("__EMOTION_{tag}__", "NERProcessing")

text = "Happy  :)  customer  feedback"
result = pipeline.process(text)
print(result)  # "Happy __EMOTION_Smile__ customer feedback"
```

**Parameters:**
- `tag_format` (str): Format for emoticon tags
- `pipeline_name` (str): Name for the pipeline

### Analysis Pipeline

For analysis without text modification:

```python
from emoticon_fix import create_analysis_pipeline

# Creates: sentiment_analysis (with metadata enabled)
pipeline = create_analysis_pipeline("AnalysisOnly")

text = "Customer feedback: Great product :D but slow shipping :("
result, metadata = pipeline.process(text)

print(f"Text unchanged: {result}")
sentiment = metadata['context']['sentiment_analysis_result']
print(f"Sentiment: {sentiment.classification}")
print(f"Score: {sentiment.average_score:.3f}")
```

## Advanced Pipeline Features

### Caching

Enable caching for repeated processing of the same text:

```python
pipeline = (TextPreprocessingPipeline("CachedPipeline")
           .add_emoticon_fix()
           .enable_cache())

# First processing (computed and cached)
result1 = pipeline.process("Happy :)")

# Second processing (retrieved from cache - faster)
result2 = pipeline.process("Happy :)")

# Check cache status
print(f"Cache size: {pipeline.get_cache_size()}")
print(f"Cache hits: {pipeline.get_cache_stats()['hits']}")

# Clear cache when needed
pipeline.clear_cache()
```

**Cache Methods:**
- `enable_cache()`: Enable caching
- `disable_cache()`: Disable caching  
- `clear_cache()`: Clear cache contents
- `get_cache_size()`: Number of cached items
- `get_cache_stats()`: Cache hit/miss statistics

### Batch Processing

Process multiple texts efficiently:

```python
pipeline = create_standard_pipeline()

texts = [
    "Happy day :)",
    "Sad news :(",
    "Excited for tomorrow :D",
    "Mixed feelings :) but also :("
]

# Process all texts
results = pipeline.process_batch(texts)
for i, result in enumerate(results):
    print(f"Text {i+1}: {result}")

# Batch processing with metadata
results, metadata_list = pipeline.process_batch(texts, collect_metadata=True)
for i, metadata in enumerate(metadata_list):
    print(f"Text {i+1} processing time: {metadata['total_time_ms']:.2f}ms")
```

### Step Management

Dynamically manage pipeline steps:

```python
pipeline = (TextPreprocessingPipeline("Manageable")
           .add_text_cleaning()
           .add_emoticon_fix()
           .add_sentiment_analysis())

# Inspect pipeline
print(f"Steps: {pipeline.get_step_names()}")
print(f"Step count: {pipeline.get_step_count()}")

# Remove a step
pipeline.remove_step("sentiment_analysis")

# Get specific step configuration
cleaning_step = pipeline.get_step("text_cleaning")
print(f"Cleaning step config: {cleaning_step}")

# Insert step at specific position
pipeline.insert_step(1, "custom_step", my_custom_function)

# Clone pipeline for variations
new_pipeline = pipeline.clone()
new_pipeline.add_replace_emoticons("__EMO_{tag}__")
```

**Step Management Methods:**
- `get_step_names()`: List of step names
- `get_step_count()`: Number of steps
- `remove_step(name)`: Remove step by name
- `get_step(name)`: Get step configuration
- `insert_step(index, name, function)`: Insert step at position
- `clone()`: Create copy of pipeline

### Metadata Collection

Collect detailed processing information:

```python
pipeline = (TextPreprocessingPipeline("MetadataPipeline")
           .add_text_cleaning()
           .add_emoticon_fix()
           .add_sentiment_analysis()
           .enable_metadata_collection())  # Always collect metadata

result, metadata = pipeline.process("Happy :D day!")

# Pipeline information
print(f"Pipeline name: {metadata['pipeline']}")
print(f"Total steps: {len(metadata['steps'])}")
print(f"Total time: {sum(step['processing_time_ms'] for step in metadata['steps']):.2f}ms")

# Per-step information
for step in metadata['steps']:
    print(f"Step '{step['step']}': {step['processing_time_ms']:.2f}ms")
    if 'output_length' in step:
        print(f"  Output length: {step['output_length']} chars")

# Context information (e.g., sentiment analysis results)
if 'context' in metadata:
    if 'sentiment_analysis_result' in metadata['context']:
        sentiment = metadata['context']['sentiment_analysis_result']
        print(f"Sentiment: {sentiment.classification}")
```

**Metadata Structure:**
```python
{
    'pipeline': 'MetadataPipeline',
    'total_time_ms': 12.34,
    'steps': [
        {
            'step': 'text_cleaning',
            'processing_time_ms': 2.1,
            'input_length': 20,
            'output_length': 18
        },
        # ... more steps
    ],
    'context': {
        'sentiment_analysis_result': SentimentAnalysis(...),
        # ... other context data
    }
}
```

## Pipeline Serialization

Save and load pipeline configurations:

```python
pipeline = (TextPreprocessingPipeline("SaveablePipeline")
           .add_text_cleaning()
           .add_emoticon_fix()
           .enable_cache())

# Export configuration
config = pipeline.to_dict()
print(config)

# Example output:
{
    "name": "SaveablePipeline",
    "steps": [
        {"name": "text_cleaning", "type": "TextCleaningStep"},
        {"name": "emoticon_fix", "type": "EmoticonFixStep"}
    ],
    "step_count": 2,
    "caching_enabled": True,
    "metadata_enabled": False,
    "creation_timestamp": "2024-01-15T10:30:00"
}

# Save to file
import json
with open('pipeline_config.json', 'w') as f:
    json.dump(config, f, indent=2)
```

## Use Case Examples

### Social Media Content Processing

```python
from emoticon_fix import create_standard_pipeline

# Pipeline optimized for social media
social_pipeline = create_standard_pipeline("SocialMedia")

posts = [
    "Just had the best coffee :D #coffeelover",
    "Traffic is terrible today :( #commute", 
    "Weekend vibes!!! :) :) Can't wait!!!"
]

processed_posts = social_pipeline.process_batch(posts)
for original, processed in zip(posts, processed_posts):
    print(f"Original:  {original}")
    print(f"Processed: {processed}")
    print()
```

### Customer Feedback Analysis

```python
# Pipeline for customer feedback processing
feedback_pipeline = (TextPreprocessingPipeline("CustomerFeedback")
                    .add_text_cleaning(normalize_whitespace=True, remove_extra_punctuation=True)
                    .add_replace_emoticons("__SENTIMENT_{tag}__")
                    .add_sentiment_analysis()
                    .enable_metadata_collection())

feedback = "Product quality is amazing!!! :D But shipping was slow... :("
result, metadata = feedback_pipeline.process(feedback)

print(f"Processed feedback: {result}")
sentiment = metadata['context']['sentiment_analysis_result']
print(f"Overall sentiment: {sentiment.classification}")
print(f"Sentiment score: {sentiment.average_score:.3f}")
```

### Research Data Preprocessing

```python
# Pipeline for research datasets
research_pipeline = (TextPreprocessingPipeline("Research")
                    .add_text_cleaning(normalize_whitespace=True)
                    .add_emoticon_fix()
                    .add_sentiment_analysis()
                    .enable_cache()  # Cache for repeated analysis
                    .enable_metadata_collection())

# Process large dataset efficiently
research_texts = ["Text with :) emotions" for _ in range(1000)]
results = research_pipeline.process_batch(research_texts)

print(f"Processed {len(results)} texts")
print(f"Cache hits: {research_pipeline.get_cache_stats()['hits']}")
print(f"Cache efficiency: {research_pipeline.get_cache_stats()['hit_rate']:.2%}")
```

### Multi-Language Content Processing

```python
# Pipeline with custom language-specific processing
def remove_non_english(text):
    """Custom step to handle non-English content"""
    import re
    # Simple example - remove non-ASCII characters
    return re.sub(r'[^\x00-\x7F]+', ' ', text)

multilang_pipeline = (TextPreprocessingPipeline("MultiLang")
                     .add_custom_step("language_filter", remove_non_english)
                     .add_text_cleaning()
                     .add_emoticon_fix())

texts = [
    "Hello world :) नमस्ते",
    "Bonjour (｡♥‿♥｡) monde",
    "Hola :D mundo"
]

results = multilang_pipeline.process_batch(texts)
for result in results:
    print(result)
```

## Performance Optimization

### Best Practices

1. **Use batch processing** for multiple texts
2. **Enable caching** for repeated processing  
3. **Order steps efficiently** - put fast steps first
4. **Minimize custom steps** - use built-in steps when possible
5. **Use prebuilt pipelines** for common use cases

### Performance Monitoring

```python
# Monitor pipeline performance
pipeline = (TextPreprocessingPipeline("Monitored")
           .add_text_cleaning()
           .add_emoticon_fix()
           .enable_metadata_collection())

# Process with timing
texts = ["Sample text :)" for _ in range(100)]
results, metadata_list = pipeline.process_batch(texts, collect_metadata=True)

# Analyze performance
total_time = sum(m['total_time_ms'] for m in metadata_list)
avg_time = total_time / len(metadata_list)

print(f"Total processing time: {total_time:.2f}ms")
print(f"Average time per text: {avg_time:.2f}ms")
print(f"Texts per second: {1000/avg_time:.1f}")
```

## Error Handling

```python
try:
    pipeline = TextPreprocessingPipeline("ErrorHandling")
    pipeline.add_emoticon_fix()
    
    result = pipeline.process("Text with :) emoticons")
    print(result)
    
except Exception as e:
    print(f"Pipeline error: {e}")
    
# Check pipeline validity
if pipeline.is_valid():
    print("Pipeline is properly configured")
else:
    print("Pipeline has configuration issues")
```

## Next Steps

- **[Analytics & Sentiment Analysis](Analytics-and-Sentiment-Analysis)** - Combine with analytics features
- **[Examples & Use Cases](Examples-and-Use-Cases)** - More real-world examples
- **[User Guide](User-Guide)** - Basic function documentation
