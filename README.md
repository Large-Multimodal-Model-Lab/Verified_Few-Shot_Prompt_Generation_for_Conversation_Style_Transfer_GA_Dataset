# Personality Classification Dataset (GA)

A text classification dataset of conversational utterances labeled on an introversion-extroversion personality spectrum.

## Files

| File | Role | Samples |
|------|------|---------|
| `Few-shot dataset(GA).json` | Few-shot examples for prompting | 140 |
| `Learning dataset(GA).json` | Training data | 30 |
| `Test dataset(GA).json` | Evaluation data | 30 |

## Data Format

Each file is a JSON array where every entry has two fields:

```json
{
    "data": "utterance text",
    "eval": "personality label"
}
```

## Label Schema

Personality is classified into 7 levels along the introversion-extroversion spectrum:

| Label | Description |
|-------|-------------|
| `extremely high introversion` | Strongest introverted tendency |
| `high introversion` | Strong introverted tendency |
| `somewhat introverted` | Mildly introverted |
| `balanced` | Neither introverted nor extroverted |
| `somewhat extroverted` | Mildly extroverted |
| `high extroversion` | Strong extroverted tendency |
| `extremely high extroversion` | Strongest extroverted tendency |

## Label Distribution

### Few-shot dataset (140 samples)
| Label | Count |
|-------|-------|
| somewhat introverted | 84 |
| somewhat extroverted | 37 |
| high extroversion | 7 |
| balanced | 6 |
| high introversion | 5 |
| extremely high introversion | 1 |

### Learning dataset (30 samples)
| Label | Count |
|-------|-------|
| somewhat introverted | 19 |
| somewhat extroverted | 5 |
| balanced | 4 |
| high introversion | 1 |
| high extroversion | 1 |

### Test dataset (30 samples)
| Label | Count |
|-------|-------|
| somewhat introverted | 17 |
| somewhat extroverted | 10 |
| balanced | 1 |
| high introversion | 1 |
| high extroversion | 1 |

## Notes

- Utterances are drawn from everyday conversations (breakfast chats, project collaboration, election discussions, etc.)
- Labels are assigned based on tone, expression style, and social engagement level
- The dataset is imbalanced, with `somewhat introverted` being the dominant label across all splits
