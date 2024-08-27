# Domain Model For KU Polls

## Iteration 1

![](https://media.discordapp.net/attachments/1143529920031641630/1277914853193027614/ku-polls_iter1_uml.png?ex=66cee673&is=66cd94f3&hm=b85f32055133df27166318dd09ed6d59784d2cf54b390dfe8945eb0e4fda216f&=&format=webp&quality=lossless&width=1230&height=135)

### Question Class
This class represents the question entity.

### Choice Class
This class represents the choice entity. One question may have many choices, thus this class has the one-to-many relationship with the Question Class.

### Vote
Vote is a view type object that keep track of the vote count for each choice.
