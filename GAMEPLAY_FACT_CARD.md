# Aurora Herb Quest - Gameplay Fact Card

## App Identity
- **App Name**: Aurora Herb Quest
- **Bundle ID**: com.rosewood.auroraherbquest.game
- **Version**: 1.0.0
- **Platform**: iOS (iPhone only)
- **Minimum iOS**: 15.0
- **Framework**: SpriteKit + Objective-C
- **Orientation**: Portrait only
- **Age Rating**: 4+
- **Network**: Fully offline, no ads, no IAP, no analytics, no tracking

## Core Gameplay Loop
1. Visitor arrives at the thermal-spring bathhouse with an element request
2. Player reads the primary, secondary, and (from chapter 2) forbidden element constraints
3. Player taps one of the active hot-spring pools to select a pool bonus
4. Player taps two herb cards from the available herb slots
5. Player taps Brew to calculate the recipe's element coordinates
6. Chain calculator sums herb coordinates plus pool bonus and scores against the visitor request
7. Successful brew adds mood, silver coins, and progress toward level completion
8. Level completes when all visitors (3-5) are served or craft limit is reached

## Herbal Library
- **Total herbs**: 24 (Icelandic-themed names)
- **Per chapter**: Subsets unlocked progressively (chapter 1 starts with 3 herbs)
- **Herb properties**: herbId (0-23), name, icelandicName, desc, five-element coordinate, preferred season, base rarity
- **Five elements**: Fire, Water, Earth, Air, Light (each herb has a coordinate value 0-N per element)

## Hot Springs (Pools)
| Pool | Icelandic Name | Element Bonus |
|------|----------------|---------------|
| Blaa | BláaLónið (Blue Lagoon) | Water-biased |
| Leynd | Leyndardalur (Secret Valley) | Earth-biased |
| Nord | Norðurljós (Aurora) | Air/Light-biased |
| Snjor | Snjór (Snow Spring) | Light-biased |

- Each level activates 1-4 pools based on chapter
- Single-pool levels auto-select that pool

## Level Progression
- **Total levels**: 50
- **Chapters**: 5 (each with 10 levels)
- **Seasons**: 4 (Spring, Summer, Autumn, Winter) cycling across levels
- **Visitor count per level**: 3-5 (scales with chapter)
- **Craft limit**: Each level has a maximum brew count
- **Star rating**: Up to 3 stars per level (150 total stars across 50 levels)
- **Silver coins**: Earned per successful visitor, tracked cumulatively

## Visitor Request System
- **Primary element**: Must meet minimum value (2+ typically)
- **Secondary element**: Must meet minimum value (1+ typically)
- **Forbidden element** (from chapter 2): Must stay under maximum value
- **Visitor names**: Wanderer, Fisher, Poet, Climber, Night Traveler (cycling)
- **Solution**: Game precomputes a valid solution herb pair + pool for each visitor

## Scoring
- Recipe score = sum of herb element coordinates + pool bonus
- Success = primary ≥ minimum AND secondary ≥ minimum AND forbidden ≤ maximum
- Stars awarded based on mood accumulated across all visitors in a level
- Silver coins awarded per successful visitor

## Mechanics
- **Chain calculator**: Sums two herb coordinates plus pool bonus into a five-element result
- **Challenge path**: From chapter 2, game computes an alternate challenge solution that satisfies constraints with a tighter margin
- **Season overlay**: Each level applies a seasonal color tint to the background
- **Safe area handling**: HUD and controls respect safe area insets
- **Progress persistence**: Unlocked levels, stars, and coins saved via ISProgressManager (NSUserDefaults)

## Monetization
- None. No ads, no in-app purchases, no subscriptions.

## Data Collection
- None. All progress saved locally on device via NSUserDefaults.

## Template Residue Check
- No tw_*, game_01_*, Template, or other template residue found in source.

## Debug UI
- `SKView.showsFPS` = NO
- `SKView.showsNodeCount` = NO
- Set explicitly in `ViewController.m`
