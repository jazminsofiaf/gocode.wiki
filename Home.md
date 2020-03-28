# About this Project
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
* first it parse the arguments, create the output file (or truncate if already exist)
* call a go routine `checkPoolSize`, where check the value of `addressToTest`. If the values is equal to zero it would end the program.
* 

