<img src="images/cover.png" alt="Sugar Smart Arcade. The arcade home page and game library, with gameplay from Word Splash, Map Quest and Jungle Climb and the mascot Nouri." width="100%">

# Sugar Smart Arcade

**Volunteer Project (Diabetes Singapore)**

A reusable outreach platform featuring 11 educational mini-games, developed to make learning about diabetes fun, challenging and relevant to visitors of all ages.

**[Play Sugar Smart Arcade](https://ds-games-theta.vercel.app/)**

| | |
|:--|:--|
| **Period** | Oct 2026 – Nov 2026 |
| **Role** | Game Developer |
| **Team** | 2 members |
| **Tech stack** | React, JavaScript, CSS, SVG, Web Audio API |
| **Source code** | Private; the deployed arcade is publicly accessible |

## Problem Context

Diabetes Singapore wanted an interactive way to educate visitors at outreach events. The challenge was to move beyond conventional quizzes and make learning about diabetes as enjoyable as the games people choose to play in their free time, while catering to visitors of all ages.

## Approach

Co-developed Sugar Smart Arcade from scratch in React, expanding an initial two-game concept into 11 educational mini-games. Analysed how popular casual games keep players coming back through simple mechanics, rewarding gameplay and a sense of achievement. Adapted these ideas to diabetes education with a Singaporean twist, creating games that are easy to learn but difficult to master.

Designed the player experience around three considerations: games should be easy to learn but difficult to master, players should feel rewarded for demonstrating knowledge, and they should have a reason to return and improve their scores.

Introduced varying difficulty levels to accommodate different ages and abilities, using mascot animations and sound effects to reward correct answers and monthly leaderboards to encourage competition and repeat play. Adapted the experience to the short, shared-device sessions of a public outreach booth.

```mermaid
flowchart TD
    A[Choose a game] --> B[Select difficulty where available]
    B --> C[Play the challenge]
    C --> D[Receive feedback and learn from answers]
    D --> E[Review the result]
    E --> F[Replay or try another game]
    E --> G[Optional local leaderboard in selected games]
    G --> F
```

## The Games

| Game | Game mechanics and educational focus |
|:--|:--|
| **Jungle Climb** | Estimate numerical answers about diabetes, health and Singapore; the closer the guess, the higher Nouri climbs. |
| **Word Splash** | Recall as many terms related to diabetes, healthy food or physical activity as possible in 90 seconds, earning more points for harder-to-find answers. |
| **Map Quest** | Identify hospitals, polyclinics and ActiveSG sports centres across Singapore in a timed map challenge. |
| **Nouri's Day Out** | Identify local landmarks from photographs and estimate their locations on a map. |
| **Body Detective** | Identify body parts associated with diabetes-related symptoms, complications and health knowledge. |
| **Find the Four** | Group 16 tiles into four related categories, with increasingly challenging word associations. |
| **Hawker Trail** | Solve a randomly generated path puzzle through a hawker centre, discovering health-related tips along the way. |
| **Plate It Right!** | Sort familiar foods into the appropriate sections of My Healthy Plate. |
| **Clue Quest** | Solve missing-letter challenges based on diabetes and healthy-living vocabulary. |
| **Sugar Showdown** | Test diabetes knowledge through timed multiple-choice questions and explanations. |
| **Snack Attack!** | Catch suitable snacks, make food swaps and maintain a scoring streak in an arcade-style challenge. |

<table>
<tr>
<td width="50%"><img src="images/trail.jpg" alt="Hawker Trail path puzzle"><br><strong>Hawker Trail</strong></td>
<td width="50%"><img src="images/body.jpg" alt="Body Detective interactive body map"><br><strong>Body Detective</strong></td>
</tr>
</table>

## How It Works

### Designing rewarding gameplay

Recognised that an estimation game should reward knowledge without requiring an exact answer. In Jungle Climb, the distance between a player's guess and the correct answer determines the score and how far the mascot climbs. Different types of questions require different error scales: being five years off a historical date is not equivalent to being five units off a quantity.

Refined the scoring curve after informal playtesting revealed that close guesses were penalised too heavily. For one historical-date question, a guess five years off originally received 29 out of 100 points; the revised scoring gave 88, while preserving 100 points for an exact answer. This made progress more rewarding without removing the challenge of giving a precise answer.

Replaced overly calculation-heavy questions with a more varied bank of general knowledge questions and introduced distinct animations and feedback to reward accurate estimates.

For Word Splash, developed a timed vocabulary challenge with a tiered scoring system that rewards more difficult terms. Instead of giving the same number of points for every accepted word, the game distinguishes familiar answers from harder-to-recall terms, giving players a sense of achievement for demonstrating greater knowledge.

Accepted common aliases and spelling variations, and introduced spelling suggestions for close matches. Recognised that a game assessing knowledge should not unnecessarily penalise a player who knows a term but mistypes it. Difficulty classifications are curated rather than derived from measured word frequency.

### Designing engaging and solvable puzzles

Developed Hawker Trail around a generated solution path that visits every cell. Placed numbered checkpoints in order along the path and added obstacles only where they do not obstruct that solution. Difficulty increases through larger grids, more checkpoints and additional walls.

```mermaid
flowchart TD
    A[Generate a full solution path] --> B[Place numbered checkpoints]
    B --> C[Add walls outside the intended path]
    C --> D[Search for alternative solutions on harder levels]
    D --> E[Block alternative routes without breaking the intended path]
    E --> F[Present a playable puzzle]
```

The construction guarantees at least one solution; harder levels use a bounded search to reduce alternative solutions, rather than claiming that every generated puzzle is uniquely solvable.

Designed Find the Four with overlapping word associations to challenge players rather than making every category immediately obvious. Automated checks validate the intended groupings and check for alternative groupings within the encoded category definitions. The checks do not eliminate every possible interpretation of a word.

### Localising the player experience

Used familiar Singaporean foods, places and expressions to make the games more relatable. Map Quest and Nouri's Day Out turn knowledge of local healthcare and recreational facilities into interactive challenges, while the food and vocabulary games draw on Singaporean eating habits and health terminology.

Developed educational content using sources including HealthHub and MOH, incorporating explanations and references so players can learn from their answers. Designed the content around familiar Singaporean foods, local locations and health vocabulary, while distinguishing illustrative examples from real-world facts.

Consolidated questions, answers, scoring rules and supporting sources with my teammate into a 52-page content review document. This gives content reviewers a structured way to check the educational material without having to complete every game. The source references and review document support accuracy and traceability, but do not substitute for clinical sign-off.

### Designing for outreach events

Designed the interface for shared touchscreens, with simple controls, large interactive elements and clear feedback. Introduced touch and keyboard alternatives where appropriate, including tap-based food sorting, rather than relying solely on precise drag-and-drop interactions.

The arcade does not require accounts and automatically returns to its home screen after inactivity, allowing the next visitor to start a new game. Selected games have monthly leaderboards stored on the device and allow optional nicknames. This provides competition and continuity on a shared screen without requiring a centralised leaderboard service.

Structured shared game navigation, scoring, question selection and feedback around reusable application components and content modules. Supported four languages through a common localisation framework, including attention to how different scripts and character combinations are displayed in letter-based games.

## Key Design Decisions

| Challenge | Refinement |
|:--|:--|
| Repetitive quizzes may not sustain interest. | Expanded the original two-game concept into estimation, vocabulary, map, puzzle and arcade-style challenges. |
| An exact-answer scoring system can discourage players who are close to the correct answer. | Introduced partial credit, differentiated rewards and visual progression. |
| A knowledgeable player may mistype a medical term. | Introduced aliases, spelling variations and suggestions for close matches. |
| Randomly generated puzzles can be impossible to solve. | Generated a complete solution first and added constraints that preserve it. |
| Visitors vary in age, ability and digital confidence. | Designed different difficulty levels, touch-friendly controls and clear feedback. |
| Repeated educational content may become predictable. | Added question rotation, varied challenges and local monthly leaderboards to support repeat play. |

## My Contributions

- Co-developed the arcade from scratch with my teammate, contributing to game concepts, mechanics, interface design and implementation.
- Designed and refined scoring systems, difficulty levels, question rotation, visual feedback and touch-friendly interactions.
- Refined gameplay through informal playtesting and feedback, and co-developed the content review materials for Diabetes Singapore.
- Collaborated on integration and preparation of the publicly accessible web app for outreach use.

## Results & Validation

- Delivered Sugar Smart Arcade, publicly launched by Diabetes Singapore at its World Diabetes Day Festival 2026.
- Designed the platform for use at future outreach events, supporting English, Chinese, Malay and Tamil, with multiple difficulty levels and local monthly leaderboards.
- Passed 120 automated tests covering game rules, scoring, question selection, puzzle solvability, localisation and shared functionality.

## Limitations & Next Steps

The arcade is intended for education rather than diagnosis or personalised medical advice. Educational content and translations require ongoing review. Leaderboards are device-specific, and the platform has no centralised player analytics, so the number of players, learning outcomes and long-term engagement have not been quantified. Further testing on actual event hardware and native-language review would strengthen future deployments.

[Back to my portfolio](https://github.com/joshualee123456)
