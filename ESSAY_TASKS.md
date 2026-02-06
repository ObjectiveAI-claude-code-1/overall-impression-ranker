# Overall Impression Ranker — Tasks

This document describes the vector completion tasks that compose the `overall-impression-ranker-depth0` function. Each task is a vector completion that receives all profiles simultaneously and produces a ranking vector (scores summing to ~1) across those profiles. The function's final output synthesizes these task outputs into a single holistic ranking.

Because this is a depth-0 function, every task is a **vector completion task** — the LLM ensemble sees all profiles side-by-side and votes probabilistically for the one it considers strongest on the given dimension.

---

## Task 1: Visual Appeal and First Impression

**What it evaluates:** The immediate visual impact of each profile's photo collection, assessed before any text is considered.

**What the ensemble sees:** All profiles' `profile_pictures` arrays presented as response options. The ensemble is prompted to evaluate purely on visual grounds: which set of photos creates the strongest positive first impression?

**Signals the ensemble weighs:**

- **Photo quality fundamentals.** Lighting, resolution, composition, and framing. Well-lit, clearly visible subjects with non-distracting backgrounds versus dark, blurry, or poorly composed images. This is not about professional equipment — it is about whether care was taken.
- **Facial expressiveness and warmth.** Genuine smiles, engaged eye contact, and approachable expressions versus neutral, guarded, or awkward ones. Humans are wired to read faces first, and the ensemble captures this instinct.
- **Physical presentation and grooming.** Evidence of self-care: clean appearance, intentional clothing choices, hair that suggests thought rather than neglect. This signals self-respect.
- **Photo variety and narrative.** Multiple contexts — social settings, outdoor activities, hobbies, travel — tell a story of a full life. A single selfie or repeated near-identical angles suggest limited investment or something being hidden.
- **Visual authenticity.** Natural, unforced presentation versus heavy filters, misleading angles, or obvious editing. The most appealing photos look real, even if thoughtfully selected.

**Why it's a separate task:** Visual first impression operates on a fundamentally different timescale and modality than text evaluation. People form visual judgments in under a second, before reading a single word. Isolating this dimension ensures the photo signal is captured cleanly, without being diluted or overridden by bio quality.

---

## Task 2: Personality and Bio Quality

**What it evaluates:** The personality, character, and human depth conveyed through the written bio and its interplay with the photos.

**What the ensemble sees:** Each profile's complete content — `bio`, `profile_pictures`, plus optional fields (`name`, `age`, `occupation`, `interests`) — presented as response options. The ensemble is prompted to evaluate which profile best communicates an appealing, genuine personality.

**Signals the ensemble weighs:**

- **Writing quality and distinctive voice.** Beyond grammar and spelling, the bio has a voice. Is it warm or cold? Playful or stiff? Specific or generic? A bio that reads like it could belong to anyone ("I love to laugh and have fun") reveals nothing. A bio with a distinctive voice reveals a real person worth knowing.
- **Humor and wit.** Genuine humor signals intelligence, social awareness, and emotional resilience. The ensemble distinguishes authentic wit from forced cleverness, and humor that invites connection from humor that keeps people at arm's length.
- **Warmth and approachability.** Word choice that includes vulnerability, openness, and inclusive language. Photos showing relaxed body language and genuine smiles. The sense that this person would be enjoyable to spend time with.
- **Intellectual and emotional depth.** References to specific books, causes, experiences, or reflections suggest a person with inner life. Surface-level consumption lists ("Netflix, pizza, dogs") suggest someone who either lacks depth or lacks the self-awareness to express it.
- **Coherence between photos and text.** If the bio emphasizes adventure, the photos should show evidence of it. If the bio is introspective, heavily posed party photos create dissonance. Coherence signals authenticity; dissonance signals performance.

**Why it's a separate task:** Personality evaluation requires reading and reasoning about text in combination with visual context. It is a slower, more deliberate judgment than visual first impression. Separating it ensures that a brilliant bio is not masked by average photos, and vice versa — each dimension gets its own clean signal before integration.

---

## Task 3: Effort and Authenticity

**What it evaluates:** The meta-signal of how much genuine thought and honest self-representation went into the profile. This is not about what the profile says, but about the quality and sincerity of the attempt to communicate.

**What the ensemble sees:** Each profile's full content presented as response options. The ensemble is prompted to evaluate which profile demonstrates the most genuine investment in self-presentation — the best combination of effort and authenticity.

**Signals the ensemble weighs:**

- **Completeness.** Has the person filled out optional fields? Are there multiple photos or just one? Is the bio a single throwaway sentence or a genuine attempt at self-description? Completeness signals investment in the process and, by extension, in a potential connection.
- **Specificity.** The single strongest signal of effort and authenticity. Generic phrases ("I love traveling, good food, and spending time with friends") describe everyone and therefore no one. Specific details ("I just got back from three weeks in Oaxaca where I took a mole-making class") describe a real person with real experiences.
- **Absence of cliches.** "Partner in crime," "looking for my adventure buddy," "fluent in sarcasm," "will lie about how we met" — these appear in millions of profiles. Using them signals low effort or low awareness. The ensemble penalizes well-worn cliches that reveal nothing distinctive.
- **Genuine self-representation versus performance.** Some profiles perform an optimized version of themselves. Others feel like slightly imperfect but honest self-presentations. Paradoxically, the imperfect version is often more attractive because it feels real. A quirk or acknowledged weakness ("I'm terrible at cooking but I make up for it with enthusiasm") is more endearing than a flawless highlight reel.
- **Photo authenticity.** A mix of candid and polished shots suggests a real person showing their real life. All heavily filtered, all professionally staged, or all from the exact same angle suggests image construction rather than genuine sharing.

**Why it's a separate task:** Effort and authenticity are meta-qualities — they are about how the profile was constructed, not what it contains. A profile can have good photos and a decent bio but still feel lazy or performative. Conversely, a profile with imperfect content can radiate genuine care. This orthogonal dimension must be captured independently to contribute meaningfully to the overall ranking.

---

## Task 4: Engagement and Conversation Potential

**What it evaluates:** How well the profile functions as an invitation to conversation. A dating profile is not an endpoint — it is a gateway to interaction. This task measures how easy and exciting it would be to reach out to this person.

**What the ensemble sees:** Each profile's full content presented as response options. The ensemble is prompted to evaluate which profile would be the easiest and most exciting to start a conversation with — which one makes you want to say something?

**Signals the ensemble weighs:**

- **Hooks and entry points.** Specific, askable details that give a potential match something to say. "I'm training for my first half-marathon" invites "How's the training going?" "I just finished reading Pachinko" invites "What did you think?" A profile without hooks leaves people with nothing to say except "Hey."
- **Approachability signals.** Some profiles, despite being impressive, feel unapproachable — they set impossibly high standards ("only message me if..."), project arrogance, or feel too polished to be real. Approachability is about feeling like this person would actually enjoy hearing from you.
- **Interest breadth and compatibility surface.** More revealed interests mean more potential connection points. A profile that only mentions fitness appeals only to fitness enthusiasts. One that mentions fitness, cooking, sci-fi novels, and board games creates four conversation paths and appeals to a much wider audience.
- **Energy and enthusiasm.** Some profiles feel alive — they convey excitement about life that would carry into a relationship. Others feel flat or obligatory, as if created reluctantly. Energy is magnetic, and it comes through in both writing tone and photo dynamism.
- **Openness and invitation.** The best profiles don't just describe — they invite. Questions ("What's the worst movie you unironically love?"), playful challenges ("I bet I can guess your coffee order"), or explicit welcomes ("Always happy to hear a good book recommendation") signal a desire to connect, not just to be admired.

**Why it's a separate task:** Conversation potential is forward-looking — it evaluates the profile not as a static artifact but as a bridge to interaction. A profile can be visually stunning, well-written, and authentic, yet still feel like a dead end if it offers no hooks or invitation. This pragmatic, interaction-focused dimension catches what the other dimensions miss.

---

## Task 5: Holistic Balance and Overall Gestalt

**What it evaluates:** The integrative, final-judgment dimension. After all individual qualities have been assessed, this task asks the question that matters most: considering absolutely everything — photos, bio, metadata, effort, personality, the complete package — which profile would you most want to meet in person?

**What the ensemble sees:** Each profile's full content presented as response options. The ensemble is prompted to make a holistic, gut-level judgment: if you could only engage with one of these profiles, which one?

**Signals the ensemble weighs:**

- **The penalty of imbalance.** Spectacular strength in one dimension combined with deficiency in another creates dissonance. Stunning photos with an empty bio, or a brilliant bio with terrible photos, both produce the feeling that something is off. The overall impression suffers from the weakest link more than it benefits from the strongest.
- **The premium of consistency.** A profile that is solidly above average in every dimension often beats one that is exceptional in two dimensions but below average in the others. Consistency signals a well-rounded person who has their life together. Reassuring beats exciting when considered holistically.
- **Narrative coherence.** When photos, bio, and metadata all reinforce the same appealing narrative — when every element points in the same direction — the total impression exceeds the sum of its parts. This coherence bonus is what makes certain profiles inexplicably compelling.
- **The "would I want to meet this person?" test.** This is judgment, not arithmetic. A profile might score slightly lower on objective metrics but higher on the ineffable quality of seeming like someone you would genuinely enjoy spending time with. The ensemble captures this intuitive preference.
- **Gut-level reaction.** The gestalt that integrates visual appeal, personality, effort, intrigue, and instinct into one instantaneous verdict. This is the reaction that dating app users make in under a second, and it is the ultimate signal the overall-impression-ranker exists to capture.

**Why it's a separate task:** The other four tasks each isolate a specific dimension. This task deliberately does not isolate — it integrates. It is the place where trade-offs resolve, where a weakness in one area can be compensated by strength in another, and where the whole becomes more (or less) than the sum of its parts. Including this as a separate task ensures the function captures the emergent, holistic quality of overall impression rather than merely averaging the component scores.

---

## How the Tasks Compose

The five tasks correspond to five vector completion calls within the function. Each task produces a ranking vector over the input profiles. The function's **output expression** combines these five vectors — using the profile's learned weights — into a single final ranking vector.

This architecture allows the Profile (learned weights) to control how much each dimension contributes to the final ranking. A profile trained on data where users prioritize visual appeal will learn to weight Task 1 more heavily. A profile trained on data where users prioritize depth and conversation potential will weight Tasks 2 and 4 more heavily. The function structure is fixed; the relative importance of each dimension is learned.

The five-task decomposition also provides **interpretability**: by examining individual task outputs alongside the final ranking, users can understand not just which profile won, but why — which dimensions drove the result and which ones held a profile back. This diagnostic capability is essential for profile optimization and coaching use cases.
