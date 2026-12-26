I work in corporate strategy and build AI tools with coding agents. I start from the problem people actually have, decide what AI should and should not do, and check the output before anyone relies on it.

### At work: internal market intelligence agent

**Problem:** My team needed quicker answers to recurring questions about the market.

**Built:** An agent in Python, FastAPI, and SQLite that collects market news and filings, then drafts short reports. Collection and report drafting run as separate services, so report experiments cannot alter the source data.

**Checked:** Automated checks flag suspicious figures, and people make the final call. The code is private because it was built for internal use.

### Personal: multi-agent content pipeline for Korean short videos (since Dec 2026)

**Problem:** A short data video takes research, a script, charts, narration, subtitles, and editing, and quality slips when each step is done differently every time.

**Built:** A pipeline in which coding agents share one rulebook and turn a script based on public sources into a finished vertical video, with animated charts, synthetic Korean narration, and subtitles.

![Agents draft a script, I approve it, agents produce the video, then I listen and judge errors. Each fix goes back into the shared rulebook.](workflow.svg)

**Checked:** I approve the script and visual direction before production. Key claims are matched to their sources, and currency conversions and ratios are recalculated.

**Korean narration:** The synthetic voice stumbles in recurring places, such as acronyms before particles, numbers with units, and long loanwords. I listen, judge what went wrong, and have each fix written into the rulebook.

**Next:** Approving the audio before a video is rendered, so that a pronunciation fix does not mean rendering everything again.

### Personal: Collabdrop (early stage)

**Problem:** Release news for character goods is scattered across press releases and fan posts, and much of it is hard to verify.

**Built:** A release calendar with fan reports from stores, using Next.js, Supabase, and the Gemini API. A daily job gathers candidates, then rules and an LLM filter out ads and unrelated posts. Dates based only on press coverage are labeled as unconfirmed.

**Checked:** I labeled 50 fan posts by hand to test how well filters pick out real store sightings. Rules combined with an LLM let fewer false matches through than the LLM alone, though only 25 posts were clear enough to score.

**Left out on purpose:** I removed the real-time stock feature after confirming that the retailers offer no public stock data. Location data is stripped from fan photos, and reports flagged by three users are hidden automatically.

---

These projects are in private repositories, so my contribution graph shows activity counts only.
