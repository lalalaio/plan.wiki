Two main priorities determine the technical architecture:

1. The tech should be cheap, even at scale.
2. The tech shouldn't take focus away from the thing we're making.

The first priority points to something distributed, maybe something blockchain-based like Ethereum. But the second priority points in the opposite direction, as the quickest way to get started is throwing everything on a central server. So to balance the two priorities, this is starting on AWS using Lambda for processing and DynamoDB for storage. That's not so complex that it will take a lot of research, and should be relatively cheap even at scale.

## Programming Language(s)

One nice thing about Lambda (and API Gateway) is different URL paths can have completely different tech. Among other languages, Lambda supports Python and Node, which both seem widely used enough to not cause much distraction (priority 2 above).

## Front-end Framework

Starting assumption is this will use React. But there's no code yet, so not too late to change that assumption.