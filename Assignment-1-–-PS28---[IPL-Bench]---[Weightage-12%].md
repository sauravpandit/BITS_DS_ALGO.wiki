# Problem Statement 1
**In this Problem, you have to write an application in Python 3.7 that maps IPL franchises and**
**players as per the below guidelines.**

Assume that you are a news reporter and you want to map which players have been associated with
a franchise (either in the past or present). For this you need to have some system of storing these
players and the franchise they have been with. Assume that you have a list of N franchises and M
players. For the sake of this assignment, let us assume that a particular player could be associated
with only two franchises at max.

**Model the following problem as a graph based problem. Clearly state how the vertices and edges can be modelled such that this graph can be used to answer the following queries efficiently**

1. List the unique franchises and players the reporter has collected in the system.
1. For a particular player, help the reporter recollect the franchises he has represented.
1. For a particular franchise, list the players that have been associated with it (past or present).
1. Identify if two players are franchise buddies. Player A and Player B are considered to be franchise buddies if they have been associated with the same franchise (not necessarily at the same time or in the same year)
1. Can two players A and B be connected such that there exists another player C where A and C are franchise buddies and C and B are franchise buddies.
1. Perform an analysis for the questions above and give the running time in terms of n

**The basic structure of the graph will be:**
```python
class IPL:
  PlayerTeam = [] #list containing player and team
  edges = [[], []] #matrix of edges/association

```
**Operations**

1. **def readInputfile(self, inputfile):**  This function reads the input file inputPS28.txt containing the name of the franchises and associated players in one line. The name of the player and franchises should be separated by a slash.

`RR / Ben Stokes / Jaydev Unadkat / Sanju Samson / Jofra Archer / G Krishnappa`

The function should create relevant vertices for the players and franchises and relevant edges to indicate the connection of a franchise and its players. Ensure that none of the players or franchises get repeated while creating the vertices of the graph. 

1. **def displayAll(self):** This function displays the total number (count) of unique players and franchises entered through the input file. It should also list out the unique players and franchises. The output of this function should be pushed into **outputPS28.txt** file. The output
format should be as mentioned below

`
--------Function displayAll--------
Total no. of franchises: 10
Total no. of players: 28
List of franchises:
RR
KXIP
KKR
SRH
MI
CSK
RCB
DD
GL
RPS
List of players:
Ben Stokes
Jaydev Unadkat
Sanju Samson
Jofra Archer
`
1. **def displayFranchises(self, player):**  This function displays all the franchises a particular player is associated with. The function reads the input franchise name from the file **promptsPS28.txt** where the search id is mentioned with the tag as shown below

`findFranchise: Ben Stokes
findFranchise: Robin Uthappa`

The output of this function should be appended into **outputPS28.txt** file. If a franchise is not found, an appropriate message should be output to the file. The output format should be as mentioned below.

```
--------Function displayFranchises --------

Player name: Ben Stokes
List of Franchises:
RR
RPS (if franchise is not found display appropriate message)
```

1. **def displayPlayers(self, franchise):** This function displays all the players associated with a franchise. The function reads the input franchise name from the file promptsPS28.txt where the search id is mentioned with the tag as shown below. 

```listPlayers: RR
listPlayers: SRH```

The output of this function should be appended into **outputPS28.txt** file. If a player is not found, an appropriate message should be output to the file. The output format should be as mentioned below.

```
--------Function displayPlayers --------

Franchise name: RR
List of Players:
Ben Stokes
Jaydev Unadkat
Sanju Samson
Jofra Archer
G Krishnappa (if player is not found, display appropriate message)

================================================================
```