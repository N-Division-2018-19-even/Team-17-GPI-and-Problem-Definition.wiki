# Problem Definition
### Design a game machine which is compact, durable ,must be entertaining to user and the mode of use has to be easy so as that even children can use and must be attractive enough to attract users. The machine has be built in less than 5000 rupees ,the sensitivity to response of the controller must be high with respect to user ,the size of the machine has to be 2 ft x 1 ft/2 ft x 2 ft ,for making it more enjoyable there must be atleast 3 levels.The machine must be partly gesture based to make it more user friendly ,it must be able to notify the start ,play and end of the play, the play duration must be displayed . It should store the user's play records.The machine must be affordable. 

# BLACK BOX

![screenshot 3](https://user-images.githubusercontent.com/46936323/52531422-64dc7280-2d3b-11e9-8951-e1febba0491a.png)

## Game Machine:

### Functions:

1.  Sensing and Data-Input

2.  Movement of shaft

3.  Notifications
## Function 1:
|           | **Sensing and Data-Input** |                                             |
|-----------|----------------------------|---------------------------------------------|
| **Steps** | **User Actions**           | **System Behavior**                         |
| 1         | Enter name                 | Storage of Name                             |
| 2         |                            | Beginning of game (Notification)            |
| 3         |                            | Activation of scoreboard                    |
| 4         |                            | Increment of Score                          |
| 5         |                            | Storage of play records                     |
| 6         |                            | Display of play duration (Notification)     |
| 7         |                            | End of game                                 |

## Function 2:
|           | **Movement of Shaft**      |                                             |
|-----------|----------------------------|---------------------------------------------|
| **Steps** | **User Actions**           | **System Behavior**                         |
| 1         | Gesture Control            | Mechanical Movement of shafts               |
| 2         |                            | Hitting the Ball                            |
| 3         |                            | Increment in Score when hit by the shafts   |

## Function 3:
|           | **Notifications**          |                                             |
|-----------|----------------------------|---------------------------------------------|
| **Steps** | **User Actions**           | **System Behavior**                         |
| 1         |                            | Production of light for ‘t’ seconds of time |
| 2         |                            | Production of sound for ‘t’ seconds of time |
| 3         |                            | Display of name                             |
| 4         |                            | Display of score                            |
| 5         |                            | Display of play duration                    |

## Functional tree

![screenshot 11](https://user-images.githubusercontent.com/46936323/52691162-f0e1da80-2f85-11e9-981c-07791394a03c.png)


## Glass Box
![screenshot 10 1](https://user-images.githubusercontent.com/46936323/52687987-38fb0000-2f7a-11e9-9f09-b90d80fc4c44.png)
