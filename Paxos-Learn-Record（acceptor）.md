
* Paxos背景
    Paxos是一个用来解决分布式一致性的容错算法。
* Paxos描述
    Paxos算法模型由三类角色组成：proposer，acceptor， learner
    proposer提出提案，acceptor认证提案，learner根据所有acceptor对提案的结果，当超过半数acceptor接受提案，则提案通过。  
  
    1. proposer和acceptor之间采用二阶段提交协议，分prepare阶段和accept阶段。
    proposer向acceptor发起提案编号为n的prepare请求，在收到prepare请求，acceptor会做出相应响应，如果acceptor已经接受过大于编号为N的请求，acceptor会忽略这个请求。如果acceptor之前有批准过提案，则返回所批准过的最大编号提案的value内容。否则响应中不包含任何提案内容。
    当proposer收到超半数acceptor的prepare响应，则proposer产生accept请求[N,Vn],当超半数prepare响应返回相同提案value内容，则Vn=value，当超半数响应中不包含任何提案，则Vn可以是proposer本次想提交的任何内容。（）
    acceptor在收到proposer的accept请求，同样要判断是否接受过大于编号为N的请求，没有则可以批准proposer的提案。（）
    2. learner选定一个提案的前提是该提案被半数以上的acceptor批准。
    learner获取提案分几种方式，acceptor在批准提案后可以主动将提案内容发送给所有learner选定（不考虑拜占庭问题），或者acceptor可以将批准后的提案发送给主learner，由主learner选定后，再发送给其他learner。为了防止主learner宕掉，可以将主learner范围扩大，形成主learner集群，集群中任意一个learner都可以在选定提案之后将提案发送给其他learner。
    3.proposer在发起二阶段请求之前，可能需要learn已经选定或者批准的最大提案编号以及相关提案内容。
    
    
    


