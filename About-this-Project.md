### Aim
The program execute a crawl, looking from peer to peer 
### Imput
when we run this projects without params the output would be:

 ` -b    Flag pour le mode beat`

 ` -o string  (Fichier de sortie du crawling)`

 `-s string   (Adresse initiale de crawling. Format [a.b.c.d]:ppp)`

It expects 
 *  -b (beat mode flag)
 *  -o < name of the output file >
 *  -s < ip:port >
 
an example of arguments could be : `go run bcexplore-struct-sfr -o example -s 172.16.237.152:808`

what would the program do with this information? lest look up a run flow

### Run flow
* first it parse the arguments, create the output file (or truncate if already exist) and save the ip:port in the variable `addessChannel`
* call a go routine `checkPoolSize`, where check the value of `addressToTest`. If the values is equal to zero it would end the program.
* Start a loop from 0 to 800, throw a go rutine `handleOnePeer` for each iteration
* In the main threat a for loop (with no condition) is executed concurrently, in which start from the ip address entered as argument connect to it and ask for neighbor peers to visit. write the new addresses to the file as it gets them.


