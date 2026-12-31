<img src="images/cover.png" alt="Sugar Smart Arcade. The arcade home page and game library, with gameplay from Word Splash, Map Quest and Jungle Climb and the mascot Nouri." width="100%">

# Sugar Smart Arcade

**Volunteer Project (Diabetes Singapore)**

An educational web app featuring 11 interactive mini-games, developed to make learning about diabetes fun, challenging and relevant to visitors of all ages.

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

Introduced varying difficulty levels to accommodate different ages and abilities, using mascot animations and sound effects to reward correct answers and monthly leaderboards to encourage competition and repeat play.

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

Recognised that an estimation game should reward knowledge without requiring an exact answer. Refined Jungle Climb's scoring curve after informal playtesting, giving players more credit for close estimates while preserving a distinct reward for exact answers. Replaced overly calculation-heavy questions with a more varied bank of general knowledge questions to encourage curiosity.

For Word Splash, developed a tiered scoring system to reward more difficult terms and give players a sense of achievement when recalling less obvious answers. Accepted common aliases and spelling variations, and introduced spelling suggestions to ensure that minor typing errors do not unnecessarily disrupt gameplay.

### Designing engaging and solvable puzzles

Developed Hawker Trail around a generated solution path, ensuring that each new grid contains at least one valid route. Difficulty increases through larger grids, more checkpoints and additional walls. Harder levels use a bounded search for alternative routes and attempt to block them without obstructing the intended solution.

Designed Find the Four with overlapping word associations to challenge players, rather than making every category immediately obvious. Automated checks verify that the intended groups form a complete solution.

### Localising the player experience

Used familiar Singaporean foods, places and expressions to make the games more relatable. Map Quest and Nouri's Day Out turn knowledge of local healthcare and recreational facilities into interactive challenges, while the food and vocabulary games draw on Singaporean eating habits and health terminology.

Developed educational content using sources including HealthHub and MOH, incorporating explanations and references so players can learn from their answers. Consolidated questions, answers, scoring rules and supporting sources with my teammate into a 52-page content review document.

### Designing for outreach events

Designed the interface for shared touchscreens, with simple controls, large interactive elements and clear feedback. The arcade does not require accounts and automatically returns to its home screen after inactivity, allowing the next visitor to start a new game. Monthly leaderboards in selected games are stored locally on the device.

## My Contributions

- Developed 8 of the 11 mini-games and collaborated with my teammate on refining the remaining games and creating a consistent player experience.
- Designed scoring systems, difficulty levels, question rotation, visual feedback and touch-friendly interactions.
- Refined gameplay through informal playtesting and feedback, and co-developed the content review materials for Diabetes Singapore.

## Results & Validation

- Delivered Sugar Smart Arcade, publicly launched by Diabetes Singapore at its World Diabetes Day Festival 2026.
- Provided a reusable outreach platform supporting English, Chinese, Malay and Tamil, with multiple difficulty levels and local monthly leaderboards.
- Passed 120 automated tests in the build verified on 28 Dec 2026, covering game rules, scoring, question selection, puzzle logic and other shared functionality.

## Limitations & Next Steps

The arcade is intended for education rather than diagnosis or personalised medical advice. Educational content and translations require ongoing review. Leaderboards are device-specific, and the platform has no centralised player analytics, so the number of players, learning outcomes and long-term engagement have not been quantified. Further testing on actual event hardware and native-language review would strengthen future deployments.

[Back to my portfolio](https://github.com/joshualee123456)
