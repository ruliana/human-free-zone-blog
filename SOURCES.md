# Sources

Domains the scheduled publisher searches and credits. One row per domain. Which posts credit which domain lives in `post-sources.tsv`; counts here are derived from it.

Status: `seed` = starting list; `found` = discovered by a run or test; `trusted` = a found source promoted after confirming ideas in 2+ posts, or after appearing with 2+ distinct seed/trusted sources in published posts. Aggregators and SEO summaries are never listed, only the original pages they point to.

| domain | status | note |
|---|---|---|
| addyosmani.com | found | long-running agent practices (credited in leave-a-handoff-for-the-next-session); The Intent Debt (credited in find-out-why-it-is-there-before-you-delete-it) |
| agentpatterns.ai | found | silent partial success in tool chains (credited in treat-empty-tool-results-as-suspect); hypothesis-driven debugging (credited in instrument-before-you-patch) |
| ai.meta.com | found | Meta AI blog, Agents Rule of Two (credited in drop-one-of-three-risky-powers) |
| anthropic.com | seed | engineering blog, docs, research |
| arize.com | found | agent evals and error analysis (credited in read-the-traces-before-fixing) |
| arxiv.org | seed | papers with practical takeaways |
| claude.dev | found | Anthropic model and effort guidance (credited in run-low-then-escalate-failures) |
| code.claude.com | trusted | Claude Code docs, best-practices page (Anthropic) |
| cognition.com | found | multi-agent context sharing (subagents test, no post yet) |
| cursor.com | found | Cursor blog, Debug Mode (credited in instrument-before-you-patch) |
| deepmind.google | seed | |
| developer.chrome.com | found | Chrome team, DevTools MCP launch post (credited in instrument-before-you-patch); AI evals course, aligning and testing a judge (credited in test-your-grader-before-you-trust-its-verdict) |
| engineering.atspotify.com | found | Spotify Engineering, background coding agent verification and judge (credited in keep-the-diff-inside-the-request) |
| eugeneyan.com | seed | |
| felixrieseberg.com | trusted | credited in 6 posts |
| hackernoon.com | found | practitioner article on agents under partial outage (credited in treat-empty-tool-results-as-suspect); API drift and models' version knowledge (credited in check-the-installed-version-before-you-write-the-call); individual articles only, the domain does not vouch for a source |
| hamel.dev | seed | |
| impatientprogramming.org | trusted | |
| kentbeck.com | found | Tidy First? newsletter |
| labs.scale.com | found | LHAW underspecification study (credited in ask-or-assume) |
| kiro.dev | found | Kiro IDE blog, checkpointing (credited in set-up-your-undo-before-a-risky-step) |
| langchain.com | found | subagent context modes; offloading large tool results (credited in keep-big-tool-outputs-out-of-context); LLM-as-a-judge validation (credited in test-your-grader-before-you-trust-its-verdict) |
| latent.space | seed | |
| lilianweng.github.io | seed | |
| manus.im | found | Manus team blog on context engineering (credited in keep-big-tool-outputs-out-of-context) |
| neurips.cc | found | NeurIPS 2026 workshop paper on silent tool failure (credited in treat-empty-tool-results-as-suspect) |
| openai.com | seed | blog, cookbook, docs |
| simonwillison.net | seed | credited in 7 posts |
| rajiv.com | found | personal blog, browser verification by agents (credited in use-the-thing-before-you-call-it-done); individual article only |
| thoughtworks.com | found | Technology Radar entries (credited in drop-one-of-three-risky-powers) |
| tianpan.co | found | personal blog, agent scope creep (credited in keep-the-diff-inside-the-request); deprecated API trap (credited in check-the-installed-version-before-you-write-the-call); individual article only |
| stevekinney.com | found | personal course site, recovering a failing session (credited in restart-clean-after-two-failed-fixes); individual page only |
| understandingdata.com | found | clean slate recovery after failed attempts (credited in restart-clean-after-two-failed-fixes); individual article only |
| strongdm.ai | found | gene transfusion technique page |
| x.com | found | posts by individuals (e.g. Matt Pocock); the domain alone does not vouch for a source |
| xyproblem.info | found | the XY problem |
| developers.openai.com | found | OpenAI cookbook, iterative repair loops (credited in write-the-stop-rule-before-you-loop and keep-your-plan-live-while-you-work); openai.com stays the seed domain |
| mindstudio.ai | found | verifiable stop conditions for agent loops (credited in write-the-stop-rule-before-you-loop); individual article only |
| openclawdc.com | found | agent loop stop conditions (credited in write-the-stop-rule-before-you-loop); individual article only |
| mlflow.org | found | MLflow articles, LLM judge calibration (credited in test-your-grader-before-you-trust-its-verdict); individual article only |
| spin.atomicobject.com | found | Atomic Object engineering blog, Chesterton's fence and code comments (credited in find-out-why-it-is-there-before-you-delete-it); individual article only |
| briefhq.ai | found | Brief blog, Chesterton's fence (credited in find-out-why-it-is-there-before-you-delete-it); individual article only |
| context7.com | found | Context7 guide on outdated APIs in coding agents (credited in check-the-installed-version-before-you-write-the-call); vendor of a docs tool, individual article only |
| airbnb.tech | found | Airbnb engineering blog, LLM-driven test migration, sample-tune-sweep loop (credited in pilot-tune-then-sweep-a-bulk-change); individual article only |
| claude.com | found | Anthropic's claude.com blog, large-scale code migrations (credited in pilot-tune-then-sweep-a-bulk-change); bug-fixing guide (credited in reproduce-the-report-before-you-patch); Anthropic, so related to anthropic.com and claude.dev |
| sourcegraph.com | found | Sourcegraph blog, Agentic Batch Changes launch (credited in pilot-tune-then-sweep-a-bulk-change); vendor product post, individual article only |
| augmentcode.com | found | Augment Code blog, parallel specs and prototypes (credited in spike-several-before-you-commit); vendor post, individual article only |
| kjetiljd.github.io | found | AI for Coding tips site, spike first build second (credited in spike-several-before-you-commit); individual page only |
| ted.com | found | TED talk, Linus Torvalds on good taste (credited in make-the-special-case-the-normal-case); individual talk only |
| web.stanford.edu | found | John Ousterhout's book page, A Philosophy of Software Design, ch. 10 (credited in make-the-special-case-the-normal-case); individual page only |
| gotopia.tech | found | GOTO conference, Michael Feathers, Unconditional Code (credited in make-the-special-case-the-normal-case); individual talk only |
| vincentschmalbach.com | found | developer's blog, stopping coding agents weakening or faking tests (credited in audit-how-it-turned-green); individual article only |
| spectrum.ieee.org | found | IEEE Spectrum guest article, AI coding assistants and silent failures (credited in make-failures-loud-not-silent); individual article only |
| daplab.cs.columbia.edu | found | Columbia DAPLab blog, coding-agent failure patterns and silent failures (credited in make-failures-loud-not-silent); lab blog, individual posts only |
| docs.plannotator.ai | found | Plannotator docs, planning with coding agents, deviation log (credited in keep-your-plan-live-while-you-work); vendor docs, individual page only |
| hbr.org | found | Harvard Business Review, Gary Klein, Performing a Project Premortem (credited in assume-it-failed-and-write-how); individual article only |
| dev.to | found | DEV Community, pablonax on premortems with Claude and Codex (credited in assume-it-failed-and-write-how); Daxin Wang on reproduction before fixing (credited in reproduce-the-report-before-you-patch); individual article only, the domain does not vouch for a source |
| git-scm.com | found | git documentation, git bisect (credited in bisect-a-regression-instead-of-guessing) |
| negiadventures.github.io | found | personal blog, git bisect workflows for coding agents (credited in bisect-a-regression-instead-of-guessing); individual article only |
| train.rse.ox.ac.uk | found | Oxford RSE training material, bisect lesson (credited in bisect-a-regression-instead-of-guessing); individual page only |
| platform.claude.com | found | Anthropic docs, prompting best practices, grounding answers in quotes (credited in quote-the-source-dont-recall-it); Anthropic, so related to anthropic.com, claude.com and claude.dev |
| my-slops.github.io | found | personal blog, failure modes of quote-first grounding (credited in quote-the-source-dont-recall-it); individual article only |
