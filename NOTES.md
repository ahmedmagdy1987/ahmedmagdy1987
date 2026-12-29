# Engineering notes

Seven notes drawn from work whose code I can't show.

## 1. Let the database decide which event is newest

*Todonado, subscriptions*

Payment webhooks are retried, and they can arrive out of order. Write each one down as it comes and an old cancellation can undo a newer purchase. The obvious handler reads the row, decides, then writes, and two of those can run at the same moment.

So the decision lives in one Postgres function. It locks the billing row, drops a repeat of the event it last applied, and refuses anything older than that event, by the provider's clock rather than ours. That clock is only precise to the second, so two events about the same subscription can tie. A tie is not enough to take access away. The tests open real parallel connections, because a mock can't show that a row lock works.

**The cost:** business logic in SQL, which is harder to read and to change. For money I'd do it again.

## 2. "Unknown" is a third answer

*Tuk Talk Thai, premium access*

When an app finds no session, the person may be signed out, still loading, or on a train with no signal. Treat all three as "not a subscriber" and people lose sight of something they have.

So the access rule has three answers: yes, no and unknown. The rule never treats "unknown" as "no". Premium lessons are still released only by the server, which checks the subscription itself.

**The cost:** without a signal the premium lessons can't load, though the free ones still do. So that screen has to say they can't be reached and the subscription is unaffected.

## 3. Tie an idempotency key to what was sent

*Checkout*

An idempotency key makes a retry safe: same key, same order. But people change the basket between attempts, and a changed basket is a different order.

So a key belongs to exactly what was sent. If the reply is lost, an identical retry reuses it; a changed order gets a new one.

But a new key can't stop a second charge. So when nobody knows whether a payment went through, that is its own state, never the same as cancelled, and a new payment has to wait while the first is being checked, whatever is in the basket.

**The cost:** now and then someone ready to pay again has to wait while the first payment is checked.

## 4. Give an AI agent a user's permissions

*Todonado, MCP server*

The quick way to let AI agents into a product is a service key and careful code. Then any bug in the careful code can become a data leak.

Here each connection belongs to one person and one workspace, and every tool reads and changes their tasks as that person. The row-level security that protects the web app limits the agent as well. Writes need an idempotency key, since agents retry. The log keeps ids and counts, not content. There is no delete tool.

**The cost:** some requests, such as deleting a task, still have to be done by hand in the app.

## 5. Compile shaders in two stages

*Circles Studios, the 3D scene*

In a long 3D scene the biggest shaders carry the code for every chapter. Compiling all of it up front holds back the first frame for the sake of scenes nobody has reached.

So the three heaviest are built twice from the same source. A reduced variant, with the later chapters cut out by a `#define`, is enough for the opening. The full programs compile in the background and take over when they are ready. Both share the same uniforms and the same code for the opening, so the opening doesn't jump at the swap. If someone lands further down the page, everything compiles before the scene appears.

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
