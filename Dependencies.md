Verify Mininet is installed:  
`$ mn --version`  
`2.2.0b1`  
Verify Ryu is installed:  
`$ ryu-manager --version`  
`ryu-manager 3.0`  
Verify OVS is installed:  
`$ sudo ovs-vsctl show`  
`f17d4c0d-05cf-4d72-8bdf-a89d8894b622`  
Now let's see if it's working! We are gonna run MacLearning on RYU. Then run a basic mininet topology with OVS to connect to it.  
`$ ryu-manager ~/ryu/ryu/app/simple_switch.py &`  
`$ sudo mn --controller remote`  
`mininet> pingall`  
`*** Results: 0% dropped (2/2 received)`
This means that OVS is talking with the RYU Controller. Now shut RYU down and check if you can ping:
`sudo fuser -k 6633/tcp`
You will.
Delete the currente flows and do it again.  
`sudo ovs-ofctl del-flows s1`
Now, let's test the OVS standalone mode:
`sudo ovs-vsctl set-fail-mode s1 standalone`
`sudo ovs-vsctl del-controller s1`





  


