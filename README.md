# Orlando Fernandes

**Senior Software Engineer** · React and TypeScript · Java and Spring Boot
Natal, Brazil (UTC-3) · Remote · [LinkedIn](https://www.linkedin.com/in/orlando-fernandes-de-lima-e-silva-a37a69140)

6+ years of professional software development, the last 5 focused on React and TypeScript, with backend experience in Java, Spring Boot and SQL. I care about the parts that don't show up in a screenshot: profiling before optimizing, tests that actually catch things, and READMEs that don't promise more than the code delivers.

I work AI-augmented every day, with Claude Code as a primary tool and multi-agent review as a standard quality gate.

---

### Selected projects

Personal projects. Each README says what works and what doesn't.

- **[ai-dlh](https://github.com/orlandol23/ai-dlh)** · Learning platform with AI-generated modules and server-graded quizzes. React, tRPC on Node.js and PostgreSQL, with failover across AI providers and a crash-safe queue for blockchain writes (testnet).
- **[production-rag-react-docs](https://github.com/orlandol23/production-rag-react-docs)** · Question answering over the React docs with cited sources, measured at every stage: 0.909 faithfulness on 10 reference questions, and 5 of 5 out-of-scope questions refused. Python, runs locally.
- **[event-driven-payout-pipeline](https://github.com/orlandol23/event-driven-payout-pipeline)** · Payout API and worker in Java 21, Spring Boot and PostgreSQL. Idempotency is enforced by the database; retries and a dead-letter topic run on a local Kafka broker. In progress, with simulated settlement.
- **[ai-boxing-instructor](https://github.com/orlandol23/ai-boxing-instructor)** · Boxing coach in the browser ([live demo](https://ai-boxing-instructor.vercel.app)). Pose detection runs on the device, so video never leaves it. React 19, strict TypeScript, MediaPipe, installable PWA.

---

### Two things I learned the hard way

**A 23-second UI freeze that wasn't where I thought.** A 400-item page locked up on every sort. I built a Playwright/CDP profiling harness before changing a line, and the CPU profile showed ~2,400 tooltip instances accounted for ~93% of the cost. Refactoring to a single global tooltip across 533 call sites took the sort from 16,830ms to 545ms in the production build, validated across three independent measurements.

**A background worker that quietly burned a monthly quota.** My side project's database kept hitting its compute limit with zero traffic, because a queue worker polled Postgres every 15 seconds. Slower polling wasn't enough: a serverless database bills for each time it wakes up. Making the worker event-driven, with a safety poll every 6 hours, cut idle wakeups from 240 an hour to 4 a day.

---

### Working with

**At work:** `TypeScript` `JavaScript` `React` `Next.js` `Zustand` `Storybook` `Java` `Spring Boot` `REST` `SQL` `PostgreSQL` `Jest` `Cypress` `Playwright` `Claude Code`

**In personal projects:** `Node.js` `tRPC` `Drizzle` `Tailwind` `Radix` `Vitest` `Testcontainers` `Python` `LLM APIs` `Solidity`

**Open to remote roles:** senior frontend, full-stack, or AI-native. Based in Brazil, no sponsorship needed, full overlap with the Americas.

📫 orlandu.lima@gmail.com
