# Engineering notes

Seven problems from work whose code I can't show.

## 1. Let the database decide which event is newest

*Todonado, subscriptions*

Payment webhooks are retried, and they arrive out of order. Write each one down as it comes and an old cancellation can undo a newer purchase. The obvious handler reads the row, decides, then writes, and two of those can run at the same moment.

So the decision lives in one Postgres function. It locks the billing row, drops a repeat of the event it last applied, and refuses anything older than that event, by the provider's clock rather than ours. That clock is only precise to the second, so a cancellation and the renewal that replaced it can tie. A tie is not enough to take access away. The tests open real parallel connections, because a mock cannot lose a race.

**The cost:** business logic in SQL, which is harder to read and to change. For money I'd do it again.

## 2. "Unknown" is a third answer

*Tuk Talk Thai, premium access*

When an app finds no session, the person may be signed out, still loading, or on a train with no signal. Treat all three as "not a subscriber" and people lose sight of something they have.

So the access rule has three answers: yes, no and unknown. A subscriber who loses signal is not told that the subscription is gone. Premium lessons are still released only by the server, which checks the subscription itself.

**The cost:** without a signal those lessons can't load, so that screen has to say the subscription is fine and the connection isn't.

## 3. Tie an idempotency key to what was sent

*A rule for any checkout*

An idempotency key makes a retry safe: same key, same order. But people change the basket between attempts, and a changed basket is a different order.

So a key belongs to exactly what was sent. An identical retry reuses it; a changed order gets a new one. And when nobody knows whether a payment went through, that is its own state. It is never the same as cancelled.

**The cost:** now and then someone waits a moment longer for a certain answer.

## 4. Give an AI agent a user's permissions

*Todonado, MCP server*

The quick way to let AI agents into a product is a service key and careful code. Then every bug in the careful code is a data leak.

Here each connection belongs to one person and one workspace, and every query that touches their data runs as that person. The row-level security that protects the web app limits the agent as well. Writes need an idempotency key, since agents retry. The log keeps ids and counts, not content. There is no delete tool.

**The cost:** some requests, such as deleting a task, still have to be done by hand in the app.

## 5. Compile shaders in two stages

*Scroll-driven WebGL*

A long 3D scene needs many shaders, and compiling them all up front holds back the first frame for the sake of scenes nobody has reached.

The heaviest ones can be built twice from the same source. A reduced variant, with the later chapters cut out by a `#define`, is enough for the opening. The full programs compile in the background and take over when they are ready, sharing the same uniforms so nothing jumps. If someone lands halfway down the page, everything compiles first.

**The cost:** two variants that must look identical wherever they overlap.

## 6. Only draw when the picture changes

*A video renderer*

The renderer captured a browser page frame by frame, and a 15-second clip took 93 seconds. Most of those frames were the same picture.

Each frame was already a pure function of its timestamp, so the page could also publish a key for exactly what it was showing. Now a frame is captured only when that key changes. In the recorded run the same clip took 20 seconds, with 53 captures in place of 463, and the finished file was identical byte for byte.

**The cost:** the key has to include everything visible. Miss one input and the video quietly freezes, which is why I compared the bytes and not just the look.

## 7. A feature I measured and did not ship

*Automatic word timing for audio*

I wanted captions to follow a recording word by word without timing them by hand, so I built a speech-alignment pipeline and tested it blind against 227 words with published timings.

The median error was 63 milliseconds, which is excellent. The worst were several seconds, and the model was just as confident about those. With no way to tell the good answers from the bad, a wrong highlight was worse than none. It stayed out.

**The cost:** the time it took to build. The median alone would have talked me into shipping it.
