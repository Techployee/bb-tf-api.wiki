To compare two different task forces use
```ruby
compare/tf1/tf2
```
at the end of the URL.

```ruby
http://api.techployee.com/boombeach/tf/compare/2llryqpr/8q20cvrl
```

```json
status	200
statusMessage	"Task Force compared"
lastUpdated	"2018-02-10 13:30:17"
result	
date	"2018-02-10"
tfs	
0	
tag	"#2LLRYQPR"
name	"Angry Turtles"
family	"Angry"
size	25
forcePoints	36380
intel	7
players	24
operationStarted	939
operationSuccessRate	62
highestRank	1
highestForcePoints	37731
age	939
1	
tag	"#8Q20CVRL"
name	"Angry Monkeys"
family	"Angry"
size	25
forcePoints	35812
intel	34
players	24
operationStarted	685
operationSuccessRate	58
highestRank	1
highestForcePoints	36415
age	686
comparing	
forcePoints	"Angry Turtles (568)"
highestRank	"Angry Monkeys (0)"
highestForcePoints	"Angry Turtles (1316)"
```

## Compare on a specific date

To compare two different task forces on a specific date use
```ruby
compare/tf1/tf2/date
```
at the end of the URL.

```ruby
http://api.techployee.com/boombeach/tf/compare/2llryqpr/8q20cvrl/2017-10-15
```

```json
status	200
statusMessage	"Task Force compared"
lastUpdated	"2018-02-10 13:30:17"
result	
date	"2018-02-10"
tfs	
0	
tag	"#2LLRYQPR"
name	"Angry Turtles"
family	"Angry"
size	25
forcePoints	36380
intel	7
players	24
operationStarted	939
operationSuccessRate	62
highestRank	1
highestForcePoints	37731
age	939
1	
tag	"#8Q20CVRL"
name	"Angry Monkeys"
family	"Angry"
size	25
forcePoints	35812
intel	34
players	24
operationStarted	685
operationSuccessRate	58
highestRank	1
highestForcePoints	36415
age	686
comparing	
forcePoints	"Angry Turtles (568)"
highestRank	"Angry Monkeys (0)"
highestForcePoints	"Angry Turtles (1316)"
```

