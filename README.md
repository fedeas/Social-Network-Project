# Social Network (Java Swing)

A small desktop social network built with Java Swing, plus a separate C program on sorting and searching algorithms. Both are university assignments from the Computer Engineering and Informatics degree at the University of Patras.

## Social network (Java)

A desktop app where users sign in, send friend requests by user ID and accept or reject requests they receive. All data is kept in memory with `HashMap`s, so it resets when the app closes.

**Features**
- Login and registration with email and username, with email format validation
- Main menu with friend requests, accept / reject and log out
- Send a friend request by entering another user's ID (you can't add yourself)
- Accept or decline incoming requests

| Class | Role |
| --- | --- |
| `Simulation` | Entry point: opens the login window |
| `Authenticator` | Login / registration window |
| `NetWork` | User store: maps emails to usernames and IDs to `User` objects |
| `User` | A user and their friend data |
| `Menu` | Main menu |
| `FriendRequest` | Send friend requests |
| `Accept_Reject_Friends` | Accept or decline requests |

**Run it**

The classes are in the `social.network` package. Put the `.java` files in a `social/network/` folder, then:

```bash
javac social/network/*.java
java social.network.Simulation
```

## Sorting and searching in C (`project.c`)

A command-line program that reads timestamped temperature and humidity readings (`tempm.txt`, `hum.txt`) and compares classic algorithms on them:

- **Sorting:** merge sort and quicksort on temperatures; heap sort and counting sort on humidity
- **Searching by timestamp:** binary search and interpolation search
- **Binary search trees:** a BST keyed by temperature and one keyed by day, printed as a tree and traversed in order

```bash
gcc project.c -o project -lm
./project   # expects tempm.txt and hum.txt in the same folder
```
