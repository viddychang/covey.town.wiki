## Project Statement
In Covey.Town, users can interact with each other remotely and have video calls to collaborate on projects or have casual conversations. What happens when two users need to send text-copy for a paper for a group project? What happens a presentation is given and the other users want to ask questions? The current solution to this would be for a user to open up a different application (such as email) to complete the task. For the latter issue, users might talk over each other and it would be difficult to field questions so it may result in needing something like Slack or Google Forms to organize questions without interrupting the speaker. As trivial as the problem may be, it causes friction for users as it requires them to step out of the Covey.Town application. Our proposed project will be to solve this problem by allowing users to send direct messages to other users within Covey.Town so that users do not have to switch applications and therefore reduces friction in their work-flows.

We are interested in building this feature because of the value it can deliver to users. Covey.Town is an application designed to give a space for users to communicate with one another remotely. Offering multiple communication channels will give users more freedom to interact with each other the way they prefer while also simulating a “room” feeling. With this added value, we also believe that user retention will increase as friction is removed from accomplishing tasks. Finally, this project would provide an opportunity to practice utilizing technologies and frameworks that we are likely to encounter again such as MongoDB potentially.

## User stories and acceptance criteria

![](https://f.hubspotusercontent20.net/hubfs/2482872/Screen%20Shot%202021-04-11%20at%208.41.27%20PM.png)

## High-Level Architecture

![](https://f.hubspotusercontent20.net/hubfs/2482872/Screen%20Shot%202021-04-11%20at%208.46.49%20PM.png)

Front-End
- The front-end has two main components - A chat text area component and a Message viewer component.
- The chat text area component maps to the small text area where the user can type a message after he joins the room.
- The message viewer component is responsible for the panel that displays all the messages exchanged in the room.

Back-End
- The client handles all the communication with the server and helps populate the data onto the front-end UI components.
- The server listens for new connections and any messages from the users of the room.
- The messages are then stored in the database (MongoDB in our implementation) along with the timestamp which helps displaying the messages - in the same order as they were sent, to any new users that join the room.

