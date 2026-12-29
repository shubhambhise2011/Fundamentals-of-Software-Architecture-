# ADR example

This is the example Architectural Decision Record (ADR) from *Fundamentals of Software Architecture* by Mark Richards and Neal Ford, written in my own words. It uses the [Going, Going, Gone](going-going-gone.md) case study. The book calls the service "Bidder Tracker" here and "Bid Tracker" in the microservices diagram.

## ADR 76. Separate queues for Bid Streamer and Bidder Tracker services

### Status

Accepted

### Context

When Bid Capture receives a bid, it has to pass it to both Bid Streamer and Bidder Tracker. There are three ways to do this:

- one topic that both services listen to (pub/sub)
- a separate queue for each service (point-to-point)
- REST calls through the Online Auction API layer

### Decision

We will use a separate queue for each of the two services.

Reasons:

- **One-way communication:** Bid Capture needs nothing back from either service.
- **Order matters:** Bid Streamer must get bids in the exact order Bid Capture accepted them. Queues work first in, first out (FIFO), so they keep that order.
- **Each service needs different bids:** several people may bid the same amount. Bid Streamer needs only the first bid at each amount, but Bidder Tracker needs all of them. With a shared topic, Bid Streamer would have to filter out the repeats, and its instances would have to share state to do that.
- **The services run at different speeds:** Bid Streamer keeps an item's bids in an in-memory cache. Bidder Tracker writes to a database, so it is slower and may need backpressure, which means slowing the flow of incoming bids. Its own queue gives one place to do that.

### Consequences

- The message queues need clustering and high availability.
- Bid Capture has to send the same information to more than one queue.
- Internal bid events skip the security checks in the API layer.
  - *Update:* the architecture review board (ARB) reviewed this on 14 January 2025. It accepted the trade-off and decided that bid events between these services need no extra security checks.

### Compliance

Regular manual code reviews will check that asynchronous pub/sub messaging is used between Bid Capture, Bid Streamer, and Bidder Tracker.

> **To check:** the book says "pub/sub" here, although the decision is to use separate point-to-point queues.

### Notes

- **Author:** Subashini Nadella
- **Approved:** ARB meeting members, 14 January 2025
- **Last updated:** 14 January 2025
