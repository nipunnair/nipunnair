### Nipun Nair

I run engineering at Adobe's Real-Time CDP — the part of the stack that has to make a personalization call before the page finishes loading, at a scale where "trillions of events" is a real sentence and not a slide bullet. Before management this was streaming systems and query algorithms; a top-k query paper I co-wrote on high-dimensional sparse datasets made it into SIGMOD 2011, which is either a credential or just proof I've been doing this a long time.

Most of what I ship for work is private. This is where the rest lives.

**streaming-showdown** → [repo](https://github.com/nipunnair/streaming-showdown)
Kafka vs Redpanda vs NATS JetStream, benchmarked in Go. The first version of the benchmark lied to me — reported NATS as 9x faster than Kafka because of a measurement bug, not a real difference. [Wrote up what broke and why](https://github.com/nipunnair/streaming-showdown/blob/master/blog/01-the-benchmark-bug.md). Once the test was fixed, steady-state p50 at 500 msg/s came out to NATS 0.5ms, Kafka 7.2–7.8ms, Redpanda 11ms on a single unreplicated broker — numbers that mean something only once you've read what the setup actually was.

**Currently, unglamorously:** going back through the Stanford / DeepLearning.AI ML and deep learning specializations this year — the formal version of things I'd mostly picked up sideways — and using it as an excuse to build instead of just read:

- **Cadbury** — a personal agent on a Raspberry Pi 5 handling running-coach nudges, calendar triage, and note-taking. Less about the demo, more about finding where "agent" architectures quietly break under daily, boring use.
- A harness for measuring what agent token spend actually costs across different setups doing the same task, since most of that spend seems to disappear without anyone measuring where.
- A model comparison tool built around "which model for this job at this price," not leaderboard bragging rights.

None of the three are public yet. They'll show up here once they're past the point of only working on my machine.

Elsewhere: [LinkedIn](https://www.linkedin.com/in/nipunnair/)
