Welcome to the socksify wiki!

this an tiny http proxy

the target is to provide following feature:

1 implement transparent reverse proxy。

2 have config chain to replace some page information, just like iptables.

3 use match condition then action to do the replace.

4 the match condition should support regular rule.

5 the match execute should on the fly on the stream.

implement detail:

1 use double buffer, to execute on the fly to match stream.

2 the buffer should swap to do more match data.

3 use an match pointer to record prematch just like TCP urgent pointer handle process.
