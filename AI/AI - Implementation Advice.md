## Q&A Overflow from SQLBits
### Some good advice:
In practical terms, here is what I push clients toward when the use case demands repeatable output:

* First, a __prompt library with versioning__. Every prompt that goes into production is named, version-controlled, and changeable only through a defined process — not by whoever happens to be at the keyboard that morning. If you can’t tell me which version of which prompt produced last Tuesday’s output, you can’t debug a quality problem when one shows up.

* Second, an __evaluation rubric__. “Good” output has to be defined in advance, against criteria that can be scored. I tend to use five dimensions — accuracy, relevance, format, tone, actionability — with a 1-to-5 score on each. A prompt is only signed off when it scores 4 or above on all five across ten consecutive runs. Not one lucky run. Ten.

* Third, __retrieval grounding__ wherever it’s feasible. If the model is answering questions about your company’s policies, point it at your company’s policies through a retrieval layer rather than asking it to rely on its training. The hallucination rate on grounded retrieval is dramatically lower than on free generation, because the model is constrained to the source material rather than improvising from a blurry general memory.

* Fourth, __*mandatory* citations on factual claims__. If the output makes a claim about a specific number, date, or rule, it must point to where that claim came from. Claims without citations get treated as suspect by default.

* Fifth, a __human review gate *proportionate to the cost of error*__. AI-drafted internal meeting notes? Light review. AI-drafted client-facing analysis with regulatory implications? Two-person sign-off, every time, no exceptions. _The depth of the review should scale with the consequences of being wrong._

[Source link](https://www.gethynellis.com/will-ai-replace-us-the-sqlbits-questions-we-didnt-get-to/)
