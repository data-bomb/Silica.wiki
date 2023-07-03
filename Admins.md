![Silica Logo](https://silicagame.com/_next/static/media/silica_logo.37ea77ee.svg)

Players can be granted Powers as well as a Level that will determine what commands they have access to and who they can target.

## Powers

In order to be considered an Admin by `IsAdmin` then an admin needs to have at least one Power that is a `Yes` in the `Considered As Admin` column.
| Power  | Letter Code | Considered As Admin |
| ------------- | ------------- | ------------- |
| Slot Reservation  | a  | No  |
| Create Votes | b  | No   |
| Kick | c  | Yes  |
| Ban | d  | Yes  |
| Unban | e  | Yes  |
| Punishments | f  | Yes  |
| Change Map | g  | Yes   |
| Toggle Cheats | h  | Yes   |
| Commander | i  | Yes   |
| Skip Checks | j | No |
| Restart Round | k  | Yes   |
| Vehicles | l  | Yes    |
| Mute Temp | m | Yes   |
| Mute Forever | n  | Yes   |
| Admin Generic | o  | Yes    |
| Team Management | p  | Yes   |
| Custom 1 | q | No |
| Custom 2 | r | No   |
| Custom 3 | s | No  |
| Custom 4 | t | No  |
| Reserved 1 | u | Yes    |
| Reserved 2 | v | Yes    |
| Reserved 3 | w | Yes    |
| Reserved 4 | x | Yes   |
| Remote Console | y | Yes    |
| Root | z | Yes    |

***

## Level

The Level is a value between 0 and 255. Admins can use their Powers only in situations where they are targeting someone at the same Level as themselves or a lower Level. Non-Admins are considered as having a Level of 0, so any Admin Power could be used on a non-admin player. Multiple admins can have the same level; for example, a set of Moderator players may have level 80 while a set of Server Administrator players may have a level of 200. In this example, any of the Server Administrator players may target each other, any Moderator, or any non-admin player; however, the Moderator players could not target any of the Server Administrator players.

