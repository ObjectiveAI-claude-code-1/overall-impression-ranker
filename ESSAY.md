# Overall Impression Ranker

## What This Function Does

The overall-impression-ranker is a vector function that takes a set of dating profiles and produces a ranking — a vector of scores that sum to approximately 1, one score per profile, where higher scores indicate stronger overall profiles. It answers the question every dating app user implicitly asks in less than a second: given these profiles side by side, which ones would I actually want to engage with?

This is not a scorer of individual profiles in isolation. It is a comparator. Two profiles that would each score a 7/10 alone might score very differently when placed beside each other, because ranking is inherently relative. A bio that seems charming in isolation may feel generic when a wittier alternative sits next to it. A set of photos that seems adequate may feel effortless when compared against someone who clearly invested thought into theirs. The function captures this comparative dynamic.

## Why This Function Exists

Dating apps present users with a stream of profiles, and users make rapid, holistic judgments. These judgments are not decomposable into a simple checklist. A person does not think "photos: 8, bio: 6, interests: 7, average: 7." Instead, they form a single gestalt impression that integrates visual appeal, personality, effort, intrigue, and gut feeling into one instantaneous reaction.

The overall-impression-ranker exists to simulate that gestalt. It is the integrative layer that sits above any individual dimension — above photo quality alone, above bio quality alone, above authenticity alone — and asks: when everything is considered together, which profile makes the strongest overall case?

This matters because individual dimensions can be misleading in isolation. A profile with stunning photos but an empty bio might score well on visual appeal but poorly on engagement potential. A profile with a brilliant bio but blurry selfies might score well on personality but poorly on first impression. The overall impression is where these trade-offs resolve. It is where a slightly-above-average profile with no weaknesses can beat a profile that is exceptional in one area but deficient in another.

## The Input

The function receives a `profiles` array. Each profile is a multimodal object:

**Required fields:**
- `profile_pictures` — an array of images. This is the primary visual input. Multiple images are important because a single photo tells you almost nothing about a person; it is the collection that reveals consistency, variety, lifestyle, and effort.
- `bio` — a string. The written self-description. This is the primary textual input and carries an enormous amount of signal about personality, intelligence, humor, warmth, and self-awareness.

**Optional fields:**
- `name` — a string. Useful for personalization context but not a ranking factor itself.
- `age` — an integer. Provides context for evaluating age-appropriate presentation but should not bias ranking.
- `occupation` — a string. Signals ambition, stability, or lifestyle, though its weight varies enormously by context.
- `interests` — an array of strings. Indicates breadth of personality, conversation potential, and compatibility surface area.

The multimodal nature of the input is critical. Photos and text together tell a richer story than either alone. A bio that says "I love hiking" paired with actual hiking photos is far more credible than the same text paired with only indoor selfies. The function must evaluate the coherence between visual and textual signals.

## The Output

A vector of numbers, one per profile, summing to approximately 1. The length equals the number of input profiles.

The output is a probability-like distribution: it does not say "this profile is a 0.8 out of 1." It says "among these specific profiles, this one captures 0.35 of the total appeal." This distinction matters. A profile that scores 0.5 in a field of two mediocre profiles would score 0.15 in a field of six strong ones. The ranking is always relative to the comparison set.

## The Five Dimensions of Evaluation

### 1. Overall Visual Appeal and First Impression

This is what registers in the first half-second. Before a single word of the bio is read, the photos have already created an impression. This dimension captures:

**Photo quality fundamentals.** Lighting, resolution, composition, and framing. A well-lit photo where the subject is clearly visible and the background is not distracting signals basic competence and care. A dark, blurry photo signals the opposite. This is not about professional photography — it is about whether the person appears to have given any thought to how they present themselves visually.

**Facial expressiveness and warmth.** A genuine smile communicates approachability. A neutral or guarded expression creates distance. Eyes that engage the camera versus eyes that look away. The micro-signals of facial expression carry enormous weight in first impressions because humans are wired to read faces before anything else.

**Physical presentation and grooming.** Not beauty in any narrow conventional sense, but the evidence of self-care. Clean appearance, appropriate clothing for the setting, hair that suggests intentionality rather than neglect. This signals self-respect, which in turn signals the capacity to respect others.

**Photo variety and narrative.** A single selfie tells almost nothing. Multiple photos that show different contexts — social settings, outdoor activities, hobbies, travel — tell a story. They suggest a full life. They also reduce the suspicion that the person is hiding something by only showing one carefully curated angle.

**Authenticity of visual presentation.** Heavy filters, extreme angles designed to mislead, or photos that appear significantly edited undermine trust. The most appealing visual presentations tend to look natural and unforced, even if some thought went into their selection.

### 2. Personality Expression Through Bio and Photos

This is where the profile transitions from a visual impression to a sense of who the person actually is. Personality expression is about the signals — intentional and unintentional — that reveal character, humor, intelligence, and emotional depth.

**Writing quality and voice.** Grammar and spelling are baseline signals of education and effort. But beyond mechanics, the bio has a voice — is it warm or cold? Playful or serious? Self-deprecating or self-aggrandizing? Specific or generic? The voice is the personality. A bio that reads like it was written by a committee ("I love to laugh and have fun") reveals nothing. A bio with a distinctive voice ("I will argue passionately that pineapple belongs on pizza and I will lose every time") reveals a real person.

**Humor and wit.** Humor is among the most valued traits in dating contexts because it signals intelligence, social awareness, and emotional resilience. But humor in a bio is tricky — what reads as funny to one person reads as trying-too-hard to another. The function must be sensitive to genuine wit versus forced cleverness, and to humor that invites connection versus humor that keeps people at arm's length.

**Warmth and approachability.** Some profiles radiate warmth — they make you feel like you would enjoy spending time with this person. Others, despite being objectively impressive, feel cold or intimidating. Warmth comes through in word choice (inclusive language, vulnerability, openness) and in photos (genuine smiles, relaxed body language, social settings).

**Depth versus superficiality.** A profile that mentions specific books, causes, experiences, or reflections suggests intellectual and emotional depth. A profile that lists only surface-level consumption habits ("Netflix, pizza, dogs") suggests someone who either lacks depth or lacks the self-awareness to communicate it. Depth is attractive because it promises that conversation will be interesting.

**Coherence between photos and text.** The bio and photos should tell a consistent story. If the bio emphasizes adventure and spontaneity, the photos should show some evidence of that. If the bio is introspective and literary, heavily posed party photos create dissonance. Coherence signals authenticity; dissonance signals performance.

### 3. Effort and Authenticity Signals

This dimension captures the meta-signal: how much thought and genuine self-representation went into the profile? Effort is attractive because it signals that the person takes the process seriously — and by extension, that they would take a potential relationship seriously.

**Completeness.** Has the person filled out the optional fields? Are there multiple photos or just one? Is the bio a single sentence or a genuine attempt at self-description? Completeness signals investment.

**Specificity.** Generic profiles ("I love traveling, good food, and spending time with friends") describe essentially everyone and therefore describe no one. Specific profiles ("I just got back from three weeks in Oaxaca where I took a mole-making class and it was the hardest thing I've ever done in a kitchen") describe a real person with real experiences. Specificity is the single strongest signal of effort and authenticity.

**Absence of cliches.** "Partner in crime," "looking for my adventure buddy," "fluent in sarcasm," "will lie about how we met" — these phrases appear in millions of profiles. Using them signals that the person either didn't think very hard about their profile or doesn't realize how common these phrases are. Neither is a great sign.

**Genuine self-representation versus performance.** Some profiles are clearly performing a version of themselves optimized for maximum appeal. Others feel like genuine, slightly imperfect self-presentations. Paradoxically, the slightly imperfect version is often more attractive because it feels real. A bio that acknowledges a quirk or a weakness ("I'm terrible at cooking but I make up for it with enthusiasm") is more endearing than one that presents a flawless highlight reel.

**Photo authenticity.** Candid shots mixed with more polished ones suggest a real person showing their real life. All heavily filtered, all professionally shot, or all taken at the exact same angle suggest someone constructing an image rather than sharing their reality.

### 4. Engagement and Conversation Potential

A dating profile is not an end in itself — it is an invitation to conversation. The best profiles make it easy and exciting to reach out. This dimension evaluates how well the profile functions as a conversation catalyst.

**Hooks and entry points.** Does the profile contain specific, askable details? "I'm training for my first half-marathon" invites "How's the training going?" "I just finished reading Pachinko" invites "What did you think of it?" A profile without hooks leaves potential matches with nothing to say except "Hey."

**Approachability signals.** Some profiles, despite being impressive, feel unapproachable — either because they set impossibly high standards ("only message me if..."), project arrogance, or simply feel too polished to be real. Approachability is about feeling like this person would actually enjoy hearing from you.

**Interest breadth and compatibility surface.** The more interests and dimensions a profile reveals, the more potential points of connection exist. A profile that only mentions fitness appeals only to other fitness enthusiasts. A profile that mentions fitness, cooking, sci-fi novels, and board games creates four different conversation paths and appeals to a much wider audience.

**Energy and enthusiasm.** Some profiles feel alive — they convey that this person is excited about their life and would bring that energy to a relationship. Others feel flat or obligatory, as if the person created the profile reluctantly. Energy is magnetic, and it comes through in both the tone of writing and the dynamism of photos.

**Openness and invitation.** The best profiles don't just describe — they invite. Questions in the bio ("What's the worst movie you unironically love?"), playful challenges ("I bet I can guess your coffee order"), or explicit welcomes ("Always happy to hear a good book recommendation") signal that this person wants to connect, not just be admired.

### 5. Balance Across All Dimensions

This is the integrative dimension — the one that distinguishes the overall-impression-ranker from a simple average of the other four.

**The penalty of imbalance.** A profile that is spectacular in one dimension but deficient in another creates an uncomfortable dissonance. Stunning photos with an empty or off-putting bio, or a brilliant bio with terrible photos, both produce the sense that something is wrong. The overall impression suffers from the weakest link more than it benefits from the strongest.

**The premium of consistency.** A profile that is solidly above average in every dimension often outperforms one that is exceptional in two dimensions but below average in the other two. Consistency signals a well-rounded person who has their life together. It is reassuring rather than exciting, but in dating contexts, reassuring is underrated.

**The synthesis question.** After evaluating all dimensions, the final question is not "which profile has the highest average score?" but "which profile would I most want to meet in person?" These are subtly different questions. The first is arithmetic. The second is judgment. A profile might score slightly lower on objective metrics but higher on the ineffable quality of seeming like someone you would actually get along with.

**Gestalt over components.** The whole must be greater than the sum of the parts. A profile where the photos, bio, and metadata all reinforce the same appealing narrative — where every element points in the same direction — creates a stronger impression than the individual elements would predict. This coherence bonus is the essence of what makes one profile more compelling than another.

## How It Works as a Vector Function

The function uses `input_maps` to present each profile to the ensemble as a response option. The vector completion task shows all profiles to the LLM ensemble simultaneously and asks: considering everything — photos, bio, metadata, the complete package — which profile makes the strongest overall impression?

Each LLM in the ensemble votes probabilistically. Their votes are weighted by the profile's learned weights and combined into a single score vector. Because LLMs are inherently probabilistic, the logprobs capture not just which profile each model prefers, but how confident it is in that preference. A model that is 60/40 between two profiles contributes a nuanced signal; a model that is 95/5 contributes a strong one.

The output vector directly represents the comparative ranking. The profile with the highest score is the one the ensemble judged to have the strongest overall impression. The magnitudes capture how much stronger — a score of 0.40 versus 0.35 is a close race; a score of 0.60 versus 0.10 is a decisive one.

## Use Cases

- **Dating app recommendation engines** — ranking candidate profiles to determine display order for a given user
- **Profile optimization tools** — comparing different versions of a user's own profile to see which makes the strongest impression
- **A/B testing for profile elements** — does this photo set outperform that one? Does this bio version rank higher?
- **Research on dating preferences** — using the ensemble's voting patterns to understand what different models (simulating different preference styles) value in profiles
- **Content moderation support** — profiles that consistently rank at the bottom across diverse ensembles may warrant review for quality or policy compliance
- **Coaching and feedback** — identifying which dimensions are dragging a profile's overall ranking down, by comparing the overall rank against dimension-specific rankings from sibling functions
