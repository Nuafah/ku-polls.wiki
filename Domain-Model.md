## UML class diagram
![Blank diagram](https://github.com/Nuafah/ku-polls/assets/115055014/3413d677-f8fd-4de1-a972-fab6dffcd1df)

## Explanation
When users vote in poll questions. The Vote model will store the voted choice and users.

`User` : Represent user.

`Question` : Represents a question in the poll.

`Choice` : Represents a choice in the poll question.

`Vote` : Represent vote that records choice and user.

## Relationship

A `Question` can have many Choices.

A `User` can have many Votes on different Questions.

A `Vote` has only 1 Choice and User.