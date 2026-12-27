# EOS — Pitch

*Estimated speaking time: 4–5 minutes. Headings and stage directions are not part of the speech.*

## 1. The Problem

Hi, everyone. If you’re comfortable doing so, close your eyes for a moment. Imagine you’re facing three looming deadlines, with people counting on you to keep your promises and your own to-do list growing by the day. Oh, and on top of that, you’d like to be a superstar, make a fortune, and have life figured out. No pressure.

[Pause.]

You can open your eyes. I know that feeling all too well. Whenever I find myself in survival mode, I focus on the nearest deadline, losing sight of how I feel and gradually mistaking urgency for importance.

That’s the challenge I set out to address: the more energy I devote to deciding which priorities deserve my attention, the less I have left to act on them.

It was this experience that inspired EOS. I named it after the Greek goddess of the dawn because, for me, a new day brings both clarity of mind and renewed energy.

## 2. The Target Audience

EOS is designed for professionals aged 25 to 50, with an initial focus on three roles in IT: tech leads, product managers, and IT project managers.

While their teams rely on them to make tough decisions and keep work on track, they also need to make time for their health, their families, and their own ambitions — priorities that don’t always come with deadlines.

## 3. The Solution — Product & User Journey

When you first open EOS, you’re guided through a short breathing or focus exercise. Once you’ve completed it, you describe what’s on your mind, either by speaking or by typing.

Drawing on coaching techniques, EOS organises your thoughts into a visual map of your priorities and uses it to suggest one small step, leaving you to decide whether it’s right for you.

The cycle continues between sessions, with EOS keeping track of your priorities and updating the map as you share what’s changed. Rather than starting from scratch, you can return to an exercise, revisit a priority, or choose your next step whenever you need to.

## 4. The Value

The value of this approach lies in the distinct role each stage plays.

A short exercise helps you regain focus when you feel overwhelmed, while the visual map allows you to distinguish what feels urgent from what genuinely matters to you.

By choosing a manageable next step, you can act on a priority without having to tackle the entire problem at once.

## 5. The Solution — Technical Architecture

So, how does this work from a technical perspective? The modular architecture of EOS comprises four components: a React and TypeScript web app, a Python backend, a knowledge service, and a local language model.

The web app communicates with the backend through a FastAPI interface. Whenever a user submits a request, whether by voice or in writing, the backend retrieves relevant information from the knowledge service before passing it to the model together with the original input.

Drawing on both sources, the model generates a response tailored to the user’s current stage in the cycle: a guided exercise, a priority map, or a suggested next step. The output is then returned to the web app via the backend.

## 6. The Differentiator

EOS competes with two broad categories of tools: those designed for reflection, such as meditation apps and journals, and those built for planning, such as task trackers and project management software.

What sets EOS apart is the way it bridges the gap between reflection and action, helping you make sense of what’s on your mind, identify what matters most, and choose a manageable next step — all without having to maintain a separate planner.

## The Closing

Remember the superstar I mentioned at the beginning? You don’t always have to be that person.

Not every fire is yours to put out, nor do you have to say yes to every request to work late.

What matters is making a conscious choice about where to direct your energy, rather than letting the next deadline decide for you.

Thank you.
