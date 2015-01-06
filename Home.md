we try to solve the problem of TSP with the option to ignore nodes.


let's look at the following problem. I always have only 1 vehicle. in the base case, the vehicle starts from node "0", goes to node 1, then -->2-->3 .... -->14--->0. all the edges on this route are marked with cost -10. all other edges have cost of INFINITY, so that they are not traversible. NOTE that we use negative cost because the pure travel cost of an edge is positive, but once you pass a node, you get some "gain", and that is subtracted from the edge cost, so the net edge cost is negative.  then our goal for TSP is to find a tour , in which each node is visited at most once (note that it can be visited 0 times if needed), and the total cost is minimized (trying to achieve a very negative cost, i.e. achieving more gain).


the base algorithm can find the above ideal solution.


now, let's introduce the option to ignore nodes. if we set the cost of edges 4-->5 , and 10-->11 to be very high, say 100, and introduce a new edge 4-->11 with cost -100, then it's clear that a new tour 0---1--->2--->...4--->11-->12-->13-->14-->0 is much better than the original. here we ignore the section 5-->...-->10.

the new solution sort of can be found by adding a new edge from node 0 to each node, and back, each with cost 0. then in the solution, we let the algorithm have infinitely many vehicles. in the end it forms 2 routes, 0-->1-->2-->3--->4 -->11--->12--->13--->14-->0,  and 0--->5-->6....->10-->0
clearly the latter route should be completely ignored. 

we could do some kludgy rules to decide which of the tours are to be removed above, it can be done. but a more serious problem with this cludgy way is illustrated by the following tweaked example:

let's say we set the cost of edges 4-->5 and 10-->11 to be 20 each,and the edge 4-->11 to be -5. the original "full ring" cost is lower than the solution 1--->....4->10-->...14-->0. but the above approach of infinite vehicles is still trying to find 2 tours , and skips one useless tour.

the above example shows that the naiive "infinite vehicle" approach fails to make adjustments based on the cost of edges to some nodes. in the "salesman" analogy, some customers have low values, so if it takes lots of time to go to them, we'd rather ignore them, but if they are fairly close, it makes sense to include them again.



![](https://raw.githubusercontent.com/yangyangyyy/tsp_problem/master/tsp.png)

