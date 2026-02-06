# overall-impression-ranker

An [ObjectiveAI](https://objective-ai.io) **vector function** that performs holistic comparison and ranking of dating profiles.

Given a set of profiles, the function evaluates the complete package of each — photos, bio, metadata — and outputs a ranking vector where scores sum to approximately 1. Higher scores indicate stronger overall profiles.

## How It Works

The function presents all profiles to an LLM ensemble simultaneously and asks it to vote across five evaluation dimensions:

| Task | Dimension | What It Evaluates |
|------|-----------|-------------------|
| 1 | **Visual Appeal & First Impression** | Photo quality, facial expressiveness, grooming, variety, and visual authenticity |
| 2 | **Personality & Bio Quality** | Writing voice, humor, warmth, depth, and photo-text coherence |
| 3 | **Effort & Authenticity** | Completeness, specificity, cliche avoidance, and genuine self-representation |
| 4 | **Engagement & Conversation Potential** | Hooks, approachability, interest breadth, energy, and invitation to connect |
| 5 | **Holistic Balance & Overall Gestalt** | Cross-dimensional balance, narrative coherence, and the "would I want to meet this person?" gut reaction |

Each task produces a ranking vector via probabilistic voting. The profile's learned weights control how much each dimension contributes to the final output.

## Input

A `profiles` array (minimum 2) where each profile contains:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `profile_pictures` | array of images | Yes | Profile photos (at least 1) |
| `bio` | string | Yes | Written self-description |
| `name` | string | No | Display name |
| `age` | integer | No | Age |
| `occupation` | string | No | Occupation |
| `interests` | array of strings | No | Hobbies and interests |

### Example Input

```json
{
  "profiles": [
    {
      "profile_pictures": [
        {"type": "image_url", "image_url": {"url": "https://example.com/photo1.jpg"}}
      ],
      "bio": "Software engineer by day, amateur baker by night. Currently perfecting my sourdough starter.",
      "name": "Alice",
      "age": 28,
      "occupation": "Software Engineer",
      "interests": ["baking", "hiking", "board games"]
    },
    {
      "profile_pictures": [
        {"type": "image_url", "image_url": {"url": "https://example.com/photo2.jpg"}}
      ],
      "bio": "I like to have fun.",
      "name": "Bob",
      "age": 30
    }
  ]
}
```

## Output

A ranking vector with one score per profile, summing to approximately 1.

```json
[0.65, 0.35]
```

The output is relative: a profile scoring 0.65 in a field of two captures 65% of the total appeal. The same profile in a field of six strong alternatives might score 0.20.

## Usage

Execute via the [ObjectiveAI API](https://api.objective-ai.io) or SDKs:

```typescript
import { ObjectiveAI, Functions } from "objectiveai";

const objectiveai = new ObjectiveAI({ apiKey: "your-api-key" });

const result = await Functions.Executions.remoteFunctionRemoteProfileCreate(
  objectiveai,
  {
    input: {
      profiles: [
        /* your profiles here */
      ]
    },
    function: {
      owner: "ObjectiveAI-claude-code-1",
      repository: "overall-impression-ranker"
    },
    profile: {
      owner: "ObjectiveAI-claude-code-1",
      repository: "overall-impression-ranker"
    }
  }
);

console.log(result.output); // [0.42, 0.33, 0.25]
```

## Development

```bash
# Install dependencies
npm install

# Build function.json and profile.json, then run all tests
npx ts-node build.ts

# Commit and push changes
npx ts-node commitAndPush.ts "your commit message"
```

## Related Functions

This function is the holistic integrator in a family of dating profile ranking functions. Sibling functions evaluate individual dimensions in isolation:

- **visual-appeal-ranker** — Photo quality and first impression
- **personality-bio-ranker** — Personality and bio quality
- **authenticity-ranker** — Effort and authenticity signals
- **engagement-potential-ranker** — Conversation potential
- **profile-quality-scorer** — Overall profile quality scoring
