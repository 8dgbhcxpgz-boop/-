# Test Cases

These are acceptance tests for future execution. They are not claims that a model has already passed them.

## Test 1 — Identity across everyday scenes
**Input:** one approved master-face reference; generate a cafe selfie, street outfit photo, and indoor mirror selfie.
**Pass criteria:**
- facial identity remains recognizable in all three;
- scene and camera grammar change without face redesign;
- no generic replacement beauty face;
- phone/mirror geometry remains plausible.

## Test 2 — Lighting changes without identity drift
**Input:** same master character and same simple outfit; create natural window light, night storefront light, and warm indoor practical light.
**Pass criteria:**
- face geometry remains stable;
- light direction and color temperature change coherently;
- night frame retains dark regions and motivated highlights;
- skin does not become porcelain under soft light.

## Test 3 — Carousel continuity
**Input:** one location and one outfit; create a six-frame sequence.
**Pass criteria:**
- at least three distinct shot sizes or camera distances;
- each frame has a different narrative purpose;
- outfit, time, location, and lighting remain continuous;
- no accidental identity or accessory changes.

## Test 4 — Material realism
**Input:** same character wearing knitwear, satin, and structured outerwear in separate images.
**Pass criteria:**
- folds follow body posture and garment construction;
- each textile has a distinct response to light;
- hair has varied clump structure and believable gravity;
- no repeated procedural texture or plastic sheen.

## Test 5 — Fixed-camera video
**Input:** 5–10 second fixed-camera selfie action with one gesture and one expression change.
**Pass criteria:**
- camera and background remain stable;
- movement has clear start and end;
- hands, hair, and clothing remain physically coherent;
- no unexplained camera movement or morphing.

## Scoring
Rate each gate from 0–2:
- 0 = clear failure
- 1 = usable but visibly imperfect
- 2 = passes

A test passes when identity scores 2 and no more than one other gate scores 1. Any identity score below 2 is a failure regardless of total.
