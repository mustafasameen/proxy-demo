# PROXY

PROXY is an assistant that picks one of five new places or products from a person's history, and asks one yes/no question when the answer could change the pick. It was built for EGN 6216 AI Systems (Fall 2026) at the University of Florida. A Llama 3.1 8B model, fine-tuned and then trained on preferences, scores the five options; PROXY asks when a question could change the pick and otherwise acts alone. On 2,502 later decisions of 300 New York people the model never saw, it matches the person's real choice 50% of the time acting alone and 66% when it asks on half of the decisions; a random pick matches 20%.

Live site: https://mustafasameen.github.io/proxy-demo/

## What is on the site

- A project page with the results, the architecture and a recorded replay of the demo.
- A demo with four stories: "Question helps", "No question", "Honest miss" and "Shopping". Each one reads a person's history, scores five options, asks (or does not), and then reveals what the person really chose.

The replays read saved scores, so the site makes no model calls and needs no server or key. It is a static build (`npm run build:site`) that runs from any path, including GitHub Pages.

## Data

Places come from the New York release of Massive-STEPS (Apache 2.0), built on Semantic Trails (CC0), with venue names from Foursquare Open Source Places (Apache 2.0). Products come from the video games category of Amazon Reviews 2023 (McAuley Lab, released for research). People are shown as "Person 1" to "Person 12". Places that could reveal health, religion, sexual orientation, adult venues or a home appear only by a generic label, and map positions are snapped to about 500 m. No review text, ratings, prices or times are included. The full notice is in the code repository: https://github.com/mustafasameen/proxy-ai-systems/blob/main/app/public/data/NOTICE.md

## Code

https://github.com/mustafasameen/proxy-ai-systems

Mustafa Sameen, University of Florida.
