# Why DevOps?

> **Full story:** [Why DevOps? on my blog](https://rehababotalep.github.io/posts/why-devops/)
> This page is the quick-reference version.

## TL;DR

Waterfall delivered late, so mistakes were found late. Agile fixed that between the business and developers, but delivery to users stayed slow because of the wall between Dev and Ops. **DevOps brings Dev and Ops together to deliver software quickly *and* reliably, with continuous feedback from production.**


## The Stages of Delivering Software

| Stage | What happens |
|---|---|
| **Plan** | Understand what users need (requirements) and how it will work (design) |
| **Code** | Write the code |
| **Build** | Turn the code into a package that can run |
| **Test** | Check it works and catch problems early |
| **Release** | Approve a tested version as ready for users |
| **Deploy** | Install that version on the servers where it runs |
| **Operate** | Keep the software running |
| **Monitor** | Watch how it behaves and how people use it |

## From Waterfall to Agile to DevOps

![Waterfall vs. Agile](images/waterfall-vs-agile.png)

| | **Waterfall** | **Agile** | **DevOps** |
|---|---|---|---|
| **How work flows** | One stage at a time, once | Short iterations (1–4 weeks) | Small changes, continuously |
| **Customer sees it** | At the end of the project | Every iteration | In production, often the same day |
| **Main problem solved** | — | Late feedback from the business | Slow, risky delivery |
| **What's still broken** | Late feedback, expensive changes | Dev/Ops wall: finished work waits to ship | — |

**Running example: a password-reset feature**
- **Waterfall:** customer tries it after 15 months: *"This is not what I wanted. We needed SMS."*
- **Agile:** shown after 2 weeks, SMS added next sprint, but then it waits 3 months for the next release.
- **DevOps:** deployed the same day, monitoring catches failing SMS messages and the team fixes them fast.

## The Problem Agile Didn't Solve: The Dev/Ops Wall

- **Opposite goals:** Dev is rewarded for change, Ops for stability.
- **Throwing code over the wall:** Ops runs code they've never seen.
- **"It works on my machine":** different environments, different results.
- **Blame:** "your code" vs. "your servers" instead of fixing it together.
- **Big, scary releases:** rare manual deploys bundle months of changes, so every release is risky.

> **Agile made development fast, but it didn't make delivery fast.**

## What Is DevOps?

A **culture** and a set of **practices**, supported by tools, that bring development and operations together around one goal: **delivering valuable software quickly and reliably.**

- **Automate** build, test, and deploy
- **Ship small changes often**, so each release is low-risk
- **Share responsibility** for production
- **Monitor** everything and feed what you learn back into planning

## The DevOps Loop

![The DevOps loop](images/devops-loop.png)

The same stages, connected: **Monitor feeds back into Plan**, so every cycle improves the next one.

## Agile vs. DevOps

| | **Agile** | **DevOps** |
|---|---|---|
| **Closes the gap between** | Business and developers | Developers and operations |
| **Focuses on** | Building the right thing | Delivering and running it reliably |
| **Feedback from** | Customers, each sprint | Customers **and** the running system |
| **"Done" means** | Built and tested | Running in production and monitored |

They're partners, not rivals: **Agile helps you build the right thing. DevOps gets it to users, fast and reliably.**

## Key Takeaways

- Waterfall finds mistakes late, when they're expensive to fix.
- Agile shortened feedback between the business and developers.
- The remaining bottleneck was the wall between Dev and Ops.
- DevOps is culture and practices first, tools second.
- The goal is speed **and** reliability, with continuous feedback.

## References

- [Full article: Why DevOps?](https://rehababotalep.github.io/posts/why-devops/)
- [History: The Agile Manifesto](https://agilemanifesto.org/history.html)
- Gene Kim, Jez Humble, Patrick Debois, John Willis & Nicole Forsgren, *The DevOps Handbook*