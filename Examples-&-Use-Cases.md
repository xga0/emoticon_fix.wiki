# Examples & Use Cases

Real-world examples and practical applications of Emoticon Fix across different domains and use cases.

## Basic Examples

### Simple Emoticon Transformation

```python
from emoticon_fix import emoticon_fix

# Basic Western emoticons
text = 'test :) test :D test'
result = emoticon_fix(text)
print(result)  # Output: 'test Smile test Laugh test'

# Multiple emoticons in sentence
text = 'I am :-) but sometimes :-( and occasionally :-D'
result = emoticon_fix(text)
print(result)  # Output: 'I am Smile but sometimes Sad and occasionally Laugh'
```

### Complex Kaomoji Examples

```python
# Japanese kaomoji
text = 'Feeling (｡♥‿♥｡) today! When things go wrong ┗(＾0＾)┓ keep dancing!'
result = emoticon_fix(text)
print(result)  # Output: 'Feeling In Love today! When things go wrong Dancing Joy keep dancing!'

# Mixed Western and Eastern styles
text = 'Western :) meets Eastern (◕‿◕✿) style!'
result = emoticon_fix(text)
print(result)  # Output: 'Western Smile meets Eastern Sweet Smile style!'
```

### Text Cleaning Examples

```python
from emoticon_fix import remove_emoticons, replace_emoticons

# Remove emoticons completely
text = 'This message :D contains some (｡♥‿♥｡) emoticons that need to be removed!'
result = remove_emoticons(text)
print(result)  # Output: 'This message contains some emoticons that need to be removed!'

# NER-friendly tagging
text = 'Happy customers :) are returning customers!'
result = replace_emoticons(text)
print(result)  # Output: 'Happy customers __EMO_Smile__ are returning customers!'

# Custom tag format
text = 'User feedback: Product was great :D but shipping was slow :('
result = replace_emoticons(text, tag_format="<EMOTION type='{tag}'>")
print(result)  # Output: 'User feedback: Product was great <EMOTION type='Laugh'> but shipping was slow <EMOTION type='Sad'>'
```

## Industry Use Cases

### Social Media Analysis

Analyze sentiment across different social media platforms:

```python
from emoticon_fix import create_emotion_profile, compare_emotion_profiles, export_analysis

# Analyze posts from different user types
satisfied_customer_posts = [
    "Amazing product! :D Love it!",
    "Great customer service :)",
    "Highly recommended! (｡♥‿♥｡)",
    "Will buy again :) :)",
    "Perfect quality :D"
]

dissatisfied_customer_posts = [
    "Product was okay :/",
    "Shipping was slow :(",
    "Could be better... :/",
    "Not what I expected :(",
    "Disappointed with service :("
]

mixed_customer_posts = [
    "Mixed experience :) good product but :( bad delivery",
    "Happy with purchase :) but upset about delay :(",
    "Overall satisfied :) despite issues :/",
    "Good quality :) poor packaging :(",
    "Worth it :) eventually :/"
]

# Create emotion profiles
satisfied_profile = create_emotion_profile(satisfied_customer_posts, "Satisfied Customer")
dissatisfied_profile = create_emotion_profile(dissatisfied_customer_posts, "Dissatisfied Customer")
mixed_profile = create_emotion_profile(mixed_customer_posts, "Mixed Customer")

# Compare customer sentiment patterns
comparison = compare_emotion_profiles([satisfied_profile, dissatisfied_profile, mixed_profile])

# Export results for reporting
export_analysis(comparison, format="json", filename="customer_sentiment_analysis.json")

print("Customer Sentiment Analysis Results:")
print(f"Satisfied: {satisfied_profile.get_overall_sentiment():.3f}")
print(f"Dissatisfied: {dissatisfied_profile.get_overall_sentiment():.3f}")
print(f"Mixed: {mixed_profile.get_overall_sentiment():.3f}")
```

### Customer Service Analysis

Process customer feedback for service improvement:

```python
from emoticon_fix import TextPreprocessingPipeline, analyze_sentiment

# Customer service feedback pipeline
service_pipeline = (TextPreprocessingPipeline("CustomerService")
                   .add_text_cleaning(normalize_whitespace=True)
                   .add_replace_emoticons("__SENTIMENT_{tag}__")
                   .add_sentiment_analysis()
                   .enable_metadata_collection())

# Sample customer feedback
feedback_samples = [
    "Support team was very helpful :) resolved my issue quickly!",
    "Long wait times :( but eventually got good help :)",
    "Frustrated with service :( took forever to get response",
    "Excellent support! :D Very professional and courteous",
    "Mixed experience - helpful agent :) but slow process :("
]

# Process all feedback
results = []
for feedback in feedback_samples:
    processed, metadata = service_pipeline.process(feedback)
    sentiment = metadata['context']['sentiment_analysis_result']
    
    results.append({
        'original': feedback,
        'processed': processed,
        'sentiment': sentiment.classification,
        'score': sentiment.average_score
    })

# Analyze patterns
print("Customer Service Feedback Analysis:")
for i, result in enumerate(results, 1):
    print(f"\nFeedback {i}:")
    print(f"  Original: {result['original']}")
    print(f"  Processed: {result['processed']}")
    print(f"  Sentiment: {result['sentiment']} ({result['score']:.3f})")

# Summary statistics
positive_count = sum(1 for r in results if r['score'] > 0.2)
negative_count = sum(1 for r in results if r['score'] < -0.2)
neutral_count = len(results) - positive_count - negative_count

print(f"\nSummary: {positive_count} positive, {negative_count} negative, {neutral_count} neutral")
```

### E-commerce Review Processing

Process product reviews for sentiment analysis:

```python
from emoticon_fix import get_emoticon_statistics, create_standard_pipeline

# E-commerce review processing
ecommerce_pipeline = create_standard_pipeline("ECommerce")

# Product reviews with emoticons
product_reviews = [
    "Great product quality :) fast shipping :D",
    "Item as described :) happy with purchase",
    "Poor packaging :( product damaged :/",
    "Love it! :D :D Exceeded expectations (｡♥‿♥｡)",
    "Okay product :/ nothing special",
    "Terrible experience :( wrong item sent >:(",
    "Good value for money :) would recommend",
    "Amazing! :D Perfect for my needs :) :)",
    "Disappointing quality :( not worth the price"
]

# Process reviews and collect statistics
processed_reviews = ecommerce_pipeline.process_batch(product_reviews)
review_stats = []

for original, processed in zip(product_reviews, processed_reviews):
    stats = get_emoticon_statistics(original)
    review_stats.append({
        'original': original,
        'processed': processed,
        'emoticon_count': stats.total_emoticons,
        'sentiment': stats.average_sentiment,
        'dominant_emotion': stats.dominant_emotion
    })

# Analyze review patterns
print("E-commerce Review Analysis:")
print(f"Total reviews: {len(review_stats)}")

avg_sentiment = sum(r['sentiment'] for r in review_stats) / len(review_stats)
total_emoticons = sum(r['emoticon_count'] for r in review_stats)

print(f"Average sentiment: {avg_sentiment:.3f}")
print(f"Total emoticons found: {total_emoticons}")
print(f"Average emoticons per review: {total_emoticons/len(review_stats):.1f}")

# Top emotions in reviews
from collections import Counter
emotions = [r['dominant_emotion'] for r in review_stats if r['dominant_emotion']]
emotion_counts = Counter(emotions)
print(f"Most common emotions: {emotion_counts.most_common(3)}")
```

## Research Applications

### Academic Research - Emotional Expression Study

```python
from emoticon_fix import get_emoticon_trends, EmoticonProfile

# Longitudinal study of emotional expression
research_pipeline = (TextPreprocessingPipeline("Research")
                    .add_text_cleaning(normalize_whitespace=True)
                    .add_emoticon_fix()
                    .add_sentiment_analysis()
                    .enable_cache()
                    .enable_metadata_collection())

# Simulated diary entries over time
diary_entries = [
    "Day 1: Starting thesis project :) excited about research!",
    "Day 30: Making good progress :D literature review going well",
    "Day 60: Some challenges emerging :/ but still optimistic :)",
    "Day 90: Struggling with methodology :( feeling overwhelmed",
    "Day 120: Breakthrough moment! :D :D Everything clicking now",
    "Day 150: Writing is hard :/ but making steady progress",
    "Day 180: Stress levels high :( deadline approaching fast",
    "Day 210: Final push! :) Almost there, feeling confident",
    "Day 240: Thesis submitted! :D :D Relief and joy (｡♥‿♥｡)"
]

# Analyze emotional journey
time_labels = [f"Day {30*i + 1}" for i in range(len(diary_entries))]
trends = get_emoticon_trends(diary_entries, time_labels)

print("Academic Research - Emotional Journey Analysis:")
print(f"Study period: {len(diary_entries)} time points")
print(f"Average sentiment across period: {trends['trend_summary']['average_sentiment_across_texts']:.3f}")

# Plot emotional progression
sentiment_progression = trends['trend_summary']['sentiment_trend']
for i, sentiment in enumerate(sentiment_progression):
    day = 30 * i + 1
    emotion_state = "positive" if sentiment > 0.2 else "negative" if sentiment < -0.2 else "neutral"
    print(f"Day {day}: {sentiment:.3f} ({emotion_state})")

# Export for statistical analysis
export_analysis(trends, format="csv", filename="emotional_journey_research.csv")
```

### Content Analysis - Social Media Campaigns

```python
from emoticon_fix import batch_analyze, compare_emotion_profiles

# Campaign performance analysis
campaign_texts = {
    'Campaign_A': [
        "New product launch! :D Check it out",
        "Amazing features :) you'll love it!",
        "Limited time offer :) grab yours now",
        "Customer testimonials are great :D",
        "Thank you for the support :) :)"
    ],
    'Campaign_B': [
        "Revolutionary design (｡♥‿♥｡) innovation at its best",
        "Premium quality :D worth every penny",
        "Exclusive launch :) for our VIP customers",
        "Incredible response! :D :D Overwhelmed with joy",
        "Luxury redefined :) experience the difference"
    ],
    'Campaign_C': [
        "Good value product :) affordable pricing",
        "Decent quality :/ suitable for basic needs",
        "Okay features :) nothing extraordinary",
        "Standard offering :/ meets expectations",
        "Fair price point :) budget-friendly option"
    ]
}

# Analyze each campaign
campaign_profiles = {}
for campaign_name, texts in campaign_texts.items():
    profile = create_emotion_profile(texts, campaign_name)
    campaign_profiles[campaign_name] = profile
    
    print(f"\n{campaign_name} Analysis:")
    print(f"  Overall sentiment: {profile.get_overall_sentiment():.3f}")
    print(f"  Emotion diversity: {profile.get_emotion_diversity():.3f}")
    print(f"  Dominant emotions: {profile.get_dominant_emotions(3)}")

# Compare campaign effectiveness
comparison = compare_emotion_profiles(list(campaign_profiles.values()))
print(f"\nCampaign Comparison:")
print(f"Sentiment range: {comparison['overall_comparison']['sentiment_range']}")

# Identify most engaging campaign
best_campaign = max(comparison['profile_summaries'], 
                   key=lambda x: x['overall_sentiment'])
print(f"Most positive campaign: {best_campaign['name']} ({best_campaign['overall_sentiment']:.3f})")
```

## Time Series Analysis

### Weekly Mood Tracking

```python
# Personal mood tracking over time
weekly_posts = [
    "Week 1: Starting new job :) excited and nervous",
    "Week 2: Learning lots :D challenging but fun!",
    "Week 3: Feeling overwhelmed :( too much information",
    "Week 4: Getting better :) finding my rhythm",
    "Week 5: Confident now :D loving the work environment!",
    "Week 6: Stress again :( big project deadline approaching",
    "Week 7: Relief! :D Project completed successfully!",
    "Week 8: Balanced now :) happy with work-life balance",
    "Week 9: New challenges :/ but feeling prepared :)",
    "Week 10: Great team dynamics :D :) enjoying collaboration"
]

# Analyze mood progression
week_labels = [f"Week {i+1}" for i in range(len(weekly_posts))]
mood_trends = get_emoticon_trends(weekly_posts, week_labels)

print("Weekly Mood Tracking Analysis:")
sentiment_trend = mood_trends['trend_summary']['sentiment_trend']

# Identify mood patterns
for i, sentiment in enumerate(sentiment_trend):
    week = i + 1
    if sentiment > 0.5:
        mood = "Very Positive"
    elif sentiment > 0.1:
        mood = "Positive" 
    elif sentiment > -0.1:
        mood = "Neutral"
    elif sentiment > -0.5:
        mood = "Negative"
    else:
        mood = "Very Negative"
    
    print(f"Week {week}: {sentiment:.3f} ({mood})")

# Calculate mood volatility
import statistics
volatility = statistics.stdev(sentiment_trend)
print(f"\nMood volatility: {volatility:.3f}")
print(f"Most positive week: Week {sentiment_trend.index(max(sentiment_trend)) + 1}")
print(f"Most challenging week: Week {sentiment_trend.index(min(sentiment_trend)) + 1}")
```

### Brand Monitoring Over Time

```python
# Monitor brand sentiment over time
brand_mentions = [
    "Month 1: @Brand customer service is great :) helpful staff",
    "Month 2: @Brand new update is amazing :D loving the features!", 
    "Month 3: @Brand having issues with app :( please fix",
    "Month 4: @Brand quick response to feedback :) much better now",
    "Month 5: @Brand product quality declining :/ disappointed",
    "Month 6: @Brand back to excellent service :D :) very satisfied",
    "Month 7: @Brand new campaign is creative :) good marketing",
    "Month 8: @Brand pricing too high :( considering alternatives",
    "Month 9: @Brand loyalty program is great :) good benefits",
    "Month 10: @Brand innovation is impressive :D :D leading industry"
]

# Analyze brand sentiment evolution
month_labels = [f"Month {i+1}" for i in range(len(brand_mentions))]
brand_trends = get_emoticon_trends(brand_mentions, month_labels)

print("Brand Sentiment Monitoring:")
brand_sentiment = brand_trends['trend_summary']['sentiment_trend']

# Identify concerning periods
concerning_months = [i+1 for i, s in enumerate(brand_sentiment) if s < -0.2]
excellent_months = [i+1 for i, s in enumerate(brand_sentiment) if s > 0.6]

print(f"Concerning periods: Months {concerning_months}")
print(f"Excellent periods: Months {excellent_months}")

# Calculate brand health metrics
avg_sentiment = sum(brand_sentiment) / len(brand_sentiment)
positive_months = sum(1 for s in brand_sentiment if s > 0.1)
negative_months = sum(1 for s in brand_sentiment if s < -0.1)

print(f"\nBrand Health Metrics:")
print(f"Average sentiment: {avg_sentiment:.3f}")
print(f"Positive months: {positive_months}/{len(brand_sentiment)}")
print(f"Negative months: {negative_months}/{len(brand_sentiment)}")
print(f"Brand sentiment trend: {'Improving' if brand_sentiment[-1] > brand_sentiment[0] else 'Declining'}")
```

## Advanced Pipeline Applications

### Multi-Stage Content Processing

```python
# Complex content processing for different output formats
def create_multi_output_pipeline():
    """Create pipeline that generates multiple output formats"""
    
    # Base pipeline for cleaning
    base_pipeline = (TextPreprocessingPipeline("Base")
                    .add_text_cleaning(normalize_whitespace=True, remove_extra_punctuation=True))
    
    # Semantic pipeline (convert emoticons to meanings)
    semantic_pipeline = base_pipeline.clone()
    semantic_pipeline.add_emoticon_fix()
    
    # NER pipeline (tag emoticons for machine learning)
    ner_pipeline = base_pipeline.clone() 
    ner_pipeline.add_replace_emoticons("__EMO_{tag}__")
    
    # Clean pipeline (remove emoticons completely)
    clean_pipeline = base_pipeline.clone()
    clean_pipeline.add_remove_emoticons()
    
    return {
        'semantic': semantic_pipeline,
        'ner': ner_pipeline, 
        'clean': clean_pipeline
    }

# Process content for different downstream applications
content = "Customer feedback: Great product!!! :D Love the quality :) but shipping was slow :("

pipelines = create_multi_output_pipeline()
outputs = {}

for name, pipeline in pipelines.items():
    outputs[name] = pipeline.process(content)

print("Multi-Format Content Processing:")
print(f"Original: {content}")
print(f"Semantic: {outputs['semantic']}")
print(f"NER:      {outputs['ner']}")  
print(f"Clean:    {outputs['clean']}")
```

### Real-time Chat Processing

```python
# Simulate real-time chat processing with caching
chat_pipeline = (TextPreprocessingPipeline("RealTimeChat")
                .add_text_cleaning()
                .add_emoticon_fix()
                .add_sentiment_analysis()
                .enable_cache()
                .enable_metadata_collection())

# Simulate chat messages
chat_messages = [
    "User1: Hello everyone :)",
    "User2: Great to meet you all :D",
    "User1: Having a good day :) how about you?",
    "User3: Bit stressed today :( work is crazy",
    "User2: That's tough :( hope it gets better!",
    "User1: We're here for you :) :)",
    "User3: Thanks friends (｡♥‿♥｡) feeling better already",
    "User2: Group chat is the best :D :D"
]

print("Real-time Chat Processing:")
for message in chat_messages:
    processed, metadata = chat_pipeline.process(message)
    sentiment = metadata['context']['sentiment_analysis_result']
    processing_time = metadata['total_time_ms']
    
    print(f"{message}")
    print(f"  → {processed}")
    print(f"  → Sentiment: {sentiment.classification} ({processing_time:.1f}ms)")
    print()

# Show caching effectiveness
cache_stats = chat_pipeline.get_cache_stats()
print(f"Cache efficiency: {cache_stats['hit_rate']:.1%}")
```

## Export and Integration Examples

### Data Export for Analysis

```python
# Export analysis results in multiple formats
from emoticon_fix import export_analysis

# Comprehensive analysis
texts = [
    "Product review: Excellent quality :D highly recommended!",
    "Service feedback: Long wait times :( but helpful staff :)",
    "User comment: Average experience :/ nothing special",
    "Customer note: Amazing support! :D :D Very impressed (｡♥‿♥｡)"
]

# Analyze each text
all_stats = []
for i, text in enumerate(texts):
    stats = get_emoticon_statistics(text)
    stats.text_id = f"text_{i+1}"  # Add identifier
    stats.original_text = text      # Add original for reference
    all_stats.append(stats)

# Export in different formats
json_file = export_analysis(all_stats, format="json", filename="comprehensive_analysis.json")
csv_file = export_analysis(all_stats, format="csv", filename="comprehensive_analysis.csv")

print(f"Exported JSON: {json_file}")
print(f"Exported CSV: {csv_file}")

# Create summary report
total_texts = len(all_stats)
total_emoticons = sum(s.total_emoticons for s in all_stats)
avg_sentiment = sum(s.average_sentiment for s in all_stats) / total_texts

print(f"\nSummary Report:")
print(f"Texts analyzed: {total_texts}")
print(f"Total emoticons: {total_emoticons}")
print(f"Average sentiment: {avg_sentiment:.3f}")
```

### Integration with Data Analysis Tools

```python
# Prepare data for pandas/numpy analysis
import json

# Process dataset and prepare for analysis
dataset = [
    "Social media post with emotions :) :D",
    "Negative feedback about service :(",
    "Mixed review with both :) and :( emotions",
    "Very positive testimonial :D :D (｡♥‿♥｡)",
    "Neutral comment without strong emotions :/"
]

# Create structured data for analysis
analysis_data = []
for i, text in enumerate(dataset):
    stats = get_emoticon_statistics(text)
    sentiment = analyze_sentiment(text)
    
    record = {
        'id': i + 1,
        'text': text,
        'emoticon_count': stats.total_emoticons,
        'unique_emoticons': stats.unique_emoticons,
        'sentiment_score': sentiment.average_score,
        'sentiment_class': sentiment.classification,
        'dominant_emotion': stats.dominant_emotion,
        'emoticon_density': stats.get_emoticon_density()
    }
    analysis_data.append(record)

# Export for data science tools
with open('analysis_dataset.json', 'w') as f:
    json.dump(analysis_data, f, indent=2)

print("Dataset prepared for analysis:")
for record in analysis_data:
    print(f"ID {record['id']}: {record['sentiment_class']} ({record['sentiment_score']:.3f})")
```

These examples demonstrate the versatility of Emoticon Fix across different domains and use cases. Whether you're analyzing social media sentiment, processing customer feedback, conducting academic research, or building real-time applications, the library provides the tools needed for effective emoticon analysis and text processing.
