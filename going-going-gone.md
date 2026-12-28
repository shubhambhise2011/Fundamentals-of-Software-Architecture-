# Going, Going, Gone

## Architecture concepts

### Microservices architecture

![Going, Going, Gone microservices architecture](images/going-going-gone-microservices.svg)

Each service owns one part of the auction. Services with data to keep have their own database, and most services pass work to each other through message queues.

#### Services

- **Auction Session:** manages the workflow of an auction, such as opening it, moving to the next item, and closing it.
- **Auctioneer Capture:** captures the bids the auctioneer enters for people in the room. It is separate from Bid Capture because the two have different architecture characteristics.
- **Bid Capture:** captures bids from online bidders and passes them on. It stores nothing itself.
- **Bid Streamer:** streams accepted bids back to the bidders and the auctioneer. It has its own database.
- **Bid Tracker:** brings the online bids and the auctioneer's bids together into one record of the auction. It has its own database.
- **Payment:** handles payment after the auction is completed, through a third-party provider. It has its own database.
- **Video Capture:** takes in the live video from the camera.
- **Video Streamer:** streams the live video to the online bidders.

#### How the API layer talks to the services

Users never call the services directly. They reach the API layer, which passes each request or stream on using the protocol that suits it. The label on each arrow in the diagram is that protocol.

| Service | Protocol | Direction | Why it fits |
| --- | --- | --- | --- |
| Auction Session | REST | Both ways | The auctioneer needs an answer straight away. |
| Auctioneer Capture | AMQP | API layer to service | A bid must not be lost, and the sender need not wait. |
| Bid Capture | AMQP | API layer to service | Many bids can arrive at once, so they wait in a queue. |
| Bid Streamer | BLS | Service to API layer | Bid updates flow out continuously. |
| Video Streamer | BLS | Service to API layer | Video flows out continuously. |
| Video Capture | RTP | API layer to service | Live video must arrive with very little delay. |

The examples below are made up to explain the idea. The URLs, message fields, and values are not from the book.

##### REST: ask and wait for the answer

REST uses ordinary HTTP requests. The caller sends a request and waits for the response, like a phone call.

Example: the auctioneer opens the auction for item 42.

```http
POST /auctions/42/start

200 OK
{ "auctionId": 42, "status": "OPEN" }
```

The auctioneer cannot continue until they know the auction is open, so waiting is the right choice here.

##### AMQP: leave a message and carry on

AMQP (Advanced Message Queuing Protocol) is a messaging protocol. The sender puts a message on a queue and carries on. The service reads it when it is ready, like posting a letter.

Example: Asha bids 5,000 on item 42. The API layer publishes this message, and Bid Capture picks it up.

```json
{ "auctionId": 42, "bidder": "Asha", "amount": 5000, "time": "10:15:02" }
```

If 1,000 people bid in the same second, the messages line up in the queue and Bid Capture works through them. With REST, all 1,000 callers would be waiting at once. Auctioneer Capture works the same way for bids made in the room.

##### BLS: keep sending updates

Both BLS arrows point up, from the service to the API layer. The service keeps sending new data and the user only watches, like a live scoreboard.

Example: after Asha's bid, Bid Streamer sends the new price to everyone.

```text
10:15:02  item 42  highest bid 5,000
10:15:04  item 42  highest bid 5,500
10:15:07  item 42  highest bid 6,000
```

Video Streamer does the same with the live video.

> **To check:** I could not find a definition of "BLS". It may be a misprint of HLS (HTTP Live Streaming), which sends video as a series of small files over HTTP. The explanation above relies only on the arrows and the service names.

##### RTP: live media with little delay

RTP (Real-time Transport Protocol) carries live audio and video. It usually runs over UDP and splits the media into small packets, each with a sequence number and a timestamp so the receiver can put them in order.

Example: the camera films the auctioneer, and the video reaches Video Capture as packets.

```text
packet 101  time 0 ms   part of frame 1
packet 102  time 0 ms   part of frame 1
packet 103  time 40 ms  part of frame 2
```

If packet 102 is lost, the video may flicker for a moment and then carry on. For live video, that is better than pausing to send it again.

#### One bid from start to finish

1. Asha places a bid, and the API layer sends it to Bid Capture over AMQP.
2. Bid Capture sends the bid to Bid Streamer, and through a queue to Bid Tracker.
3. Bid Streamer sends the new price back through the API layer to the bidders and the auctioneer.
4. Bid Tracker records the bid alongside the bids from the room.
5. When the auction ends, Bid Tracker passes the result through a queue to Payment.

#### Key observation

The protocol follows the need. Use REST when the caller needs an answer now, AMQP when the work can wait in a queue but must not be lost, and streaming when data flows continuously.
