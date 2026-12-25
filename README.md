<img src="images/cover.png" alt="Testing face morph detectors. Pick the mistakes you can live with. The app finds the setting." width="100%">

# Face morph testing platform

A web app that helps researchers test, combine and compare AI models that spot blended face photos.

| | |
|:--|:--|
| **When** | September 2026 to May 2027 (in progress) |
| **Where** | Final-year capstone, SUTD |
| **Partner** | HTX (Home Team Science and Technology Agency) |
| **Team** | Six students from two programmes |
| **My part** | The screens for combining models, comparing runs, finding a threshold and ranking results |
| **Built with** | React, TypeScript and Tailwind on my side. NestJS, Python and Redis on the team's |
| **Code** | Private, because the project belongs to HTX |

## In short

A face morph blends photos of two people into one picture that looks like both of them. If it ends up in a passport, two people could share it.

There are AI models that detect morphs. The hard part is knowing which one to trust. Two models can look equally good on paper and make very different mistakes. Our platform lets researchers run models on the same images, combine them and see the differences clearly.

## What I built

**Start from the mistakes you can accept.** Most tools ask you to pick a cut-off score, then show you the errors. Researchers often think the other way round: "I can accept wrongly flagging 5% of real people." So you type in your limit and the app finds the cut-off. If no cut-off works, it says so and shows the two closest options.

**Suggest a good mix of models.** Models often do better together, but how much should each one count? The app tries the possible mixes and suggests one, then compares it with the best single model. If combining doesn't help, you'll see that too.

**Compare up to four runs side by side.** Before showing the comparison, the app checks that the runs used the same images and settings, and warns you if they didn't.

**A leaderboard that ranks fairly.** It only ranks runs on the same dataset, and can put every run on the same cut-off first.

## How it works

```mermaid
flowchart LR
    A[Choose models<br/>and images] --> B[Set a limit<br/>on mistakes]
    B --> C[Run in the<br/>background]
    C --> D[Answer first,<br/>details after]
    D --> E[Compare<br/>and rank]
    D -. try another limit,<br/>no re-run needed .-> D
```

The last arrow is the trick. The server sends back a score for every image, so the browser can work out the results for any cut-off straight away. Trying a new one takes a moment, not a whole new run.

## Decisions that shaped it

**Plain words first.** The official terms are APCER and BPCER. The screens say "morphs missed" and "genuine wrongly flagged", with the official name beside it. Experts lose nothing, and everyone else can follow.

**One test split wasn't enough.** My first version picked the best mix on 20% of the images and checked it on the rest. With so few images to pick from, the choice was shaky. Now the images are cut into five parts and each part takes a turn as the test, so the score comes from images the choice never saw. If a dataset is too small for that, the app warns you that the score is optimistic.

**"Not available" beats a wrong number.** Some measures can't be worked out on some datasets. The app shows "n/a" and the reason, never a zero that looks like a real result.

**Nothing made up on screen.** An early design had a box saying "3 of 4 GPUs free". It looked good, but the number was invented. I removed it.

**User testing changed the design.** A run's progress bar disappeared when people left the page and came back. That led to a page with live progress for every run, a counter in the menu and a message when a run finishes.

## What makes it different

It is built around the question researchers actually ask: which model is better, and can I trust that answer? Each result opens with a one-line verdict, then three main numbers, then the details for those who want them.

## Who did what

I work on the front end with Zheng Yew, who built the overview and the first model testing pages. Jing Jie and Aik Kiat build the backend and the service that runs the models. Elisha and Zhong Yi work on a new detection model.

I plan in Figma and keep a dated log of each design decision and the reason for it. I use AI coding tools to build faster, and that log keeps the thinking ours.

## What's next

The project runs until May 2027. Next up are larger datasets, more models and more testing with the people who will use it.

## Skills this shows

| Skill | Where |
|:--|:--|
| Statistics | Five-fold testing, error trade-offs, fair ranking |
| Turning a need into a feature | Starting from acceptable mistakes, not a cut-off score |
| Interface design | Plain words, verdict first, honest gaps |
| Working in a team | A shared codebase, one branch and pull request per change |

<sub>The chart at the top is an illustration. This page contains no HTX data or results.</sub>

[Back to my profile](https://github.com/joshualee123456)
