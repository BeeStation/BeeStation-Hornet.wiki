# Overview

This is a list of primary design directions for 2025. These are high-level problems which I would like to have a focus on for the following year.

This document is intended to discuss the most important issues that I believe face the codebase, but isn't intended to serve as a design document for implementations or solutions.

This document is to be reviewed in 2026 and will be expanded as new ones come to mind.

# Design Pillar Draft

## The round must progress

- The round should feel like it is always progressing, and events are building up from each other.
- Events that can significantly impact the station should have a significant build-up.
- Items that could be used by antagonists to have a major impact on the round should require some effort to obtain.

## Success and failure should be interesting

- Design around creating scenarios in which the player could both succeed or fail.
- Succeeding or failing should create highlights of a round.
- Do not restrict players out of a mechanic entirely, instead give them chances to have meaningful consequences as a result of failure.
- Bad situations should be determined by randomness, there should be limitations about guaranteed success.
- When designing an environmental hazard, use a probability based system to determine when bad things happen.

## The Station vs The Threats

- The station should be able to visibly see the progress of the threats, even if they don't know who the threat is.
- The station should have an overarching goal, and the crew should be motivated to support that goal.
- The threats should have ultimate goals which are motivated by stopping/delaying the station's goal.
- The threat should always progress and that progression should have an impact on the station's crew, at the minimum through visible progress.

## Play your role in the story

- Every character has a role which they are encouraged to play.
- Mechanics should encourage players to be playing their role.
- Mechanics should spawn interesting situations based on the character choices that a player makes.

## Low Barrier to Entry

- The game shouldn't require reading a mountain of extreme rules and lore before you can play.
- The game should naturally revela the information that players need to fit into the world.

# Developer Constitution

## Balancing for the sake of balance

All retroactive balancing must be performed around one of the following things:
- Increasing the number of ways in which an item can be used.
- Increasing the number of interesting situations that can come out of using an item.
- Increasing how fun it is to use an item.
- Preventing an item from being unfun and unfair to be against. This requires trends and sentiment to support it, as this is the most likely to lead to unfun balancing. One off and exceptional scenarios should consider rebalancing under one of the other terms, to make the item more widely usable before attempting to remove that use under this rule.

## Consistency over Independant Function

Features that achieve their goals may be rejected if they do not fit the design pillars, as it is better to create a consistent experience that a collection of conflicting but working mechanics.

# User Experience Requirements

These requirements are not necessarilly linked to the overall design goals of the server, but are instead focused on how players play the game.

* Mechanics should be well communicated to players in game, so that they can play it without requiring external resources.
* Unless it is in the pursuit of a design pillar, effects impacting a player should be communicated so that they have some idea of what is happening.
* The control scheme should aim to be simple and highly usable, without unnecessary additional key-presses to perform trivial actions.