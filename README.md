# 1-Acre Farm Runbook: Moringa + Desi Chicken + Honeybees

A start-to-finish operating guide for an integrated 1-acre farm, written so a first-time farmer can pick it up and start. Every step covers **what** to do, **when**, **how**, and **why**. Set up for hot, dry, black-soil areas such as Amravati (Vidarbha, Maharashtra).

**Read it as a website:** https://sudo7ak.github.io/mango/ (GitHub Pages, built from the `docs/` folder).

## Chapters

0. [Start here](docs/index.md): the farm, the resource loop, how to use the runbook
1. [Before you start](docs/before-you-start.md): training, water, buyers, money, paperwork
2. [Farm layout](docs/layout.md): map of the acre and why each thing goes where it does
3. [Land, water & fencing](docs/land-and-water.md): bore well, raised beds for black soil, drip, fence
4. [Moringa](docs/moringa.md): variety, nursery, planting, pinching, pruning, pests
5. [Desi chickens](docs/chickens.md): shed, brooding, vaccines, feed, heat, free-ranging, batch cycle
6. [Honeybees](docs/honeybees.md): choosing the bee, apiary, inspections, seasons, feeding
7. [Year calendar](docs/calendar.md): first 18 months and every year after
8. [Daily & weekly routine](docs/routines.md): checklists
9. [Harvest & selling](docs/harvest-and-selling.md): pods, eggs, birds, honey, leaf powder
10. [Money](docs/money.md): costs, income, profit (research plan vs careful estimate), subsidies
11. [Problems & fixes](docs/problems.md): risks and warning signs
12. [Records](docs/records.md): notebook formats
13. [Sources & contacts](docs/sources.md): where numbers come from, what changed from the research

The original research the runbook is built on is kept in [docs/research.md](docs/research.md).

## Preview locally

```sh
gem install jekyll kramdown-parser-gfm jekyll-relative-links
jekyll serve --source docs --baseurl /mango
```

Then open http://localhost:4000/mango/. To add a chapter, create a Markdown file in `docs/` with `title` and `order` in its front matter; the menu and Previous/Next buttons pick it up automatically.
