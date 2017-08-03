Two main priorities determine the technical architecture:

1. The tech should be cheap, even at scale.
2. The tech shouldn't take focus away from the thing we're making.

The first priority points to something distributed, maybe something blockchain-based like Ethereum. But the second priority points in the opposite direction, as the quickest way to get started is throwing everything on a central server. So to balance the two priorities, this is starting on AWS using Lambda for processing and DynamoDB for storage. That's not so complex that it will take a lot of research, and should be relatively cheap even at scale.