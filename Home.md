Welcome to the Andrew-Ng-Machine-Learning wiki!

Machine Learning Tips:
 -Crew out of work in AI
 -New capability for computers

Examples:
 
_**-Database mining 数据挖掘**_
     
Learning datasets from growth of automation/web 
     
E.g. Web clicks data , media records , biology , engineering.
    
_**-Applications can't program by hand.**_
     
E.g. _Autonomous helicopter _, _handwriting recognition_ , most of _Natural Language Processing(NLP)_ , _Computer Vision_.

Definition:
  gain practice implementing and deploying this algorithms yourself.
  在实践中实现和应用这些算法。
 
# A computer program is said to learn from experience E with respect to some task T and some performance measure P,if its performantion on T ,as measured by P,improves with experience E.    ——Understanding human learning (brain,real AI)

# 计算机程序从经验E中学习，解决某一任务T，进行某一性能度量P，通过P测定在T上的表现因经验E而提高。


### **Machine-Learning Algorithms:**
---Supervised learning (the idea is that we're going to teach the computer how to do something.)  
 监督学习

---Unsupervised learning (we're going to let it learn by itself)  
 非监督学习

Other buzz terms: (其他的热词)

1. Reinforcement learning 强化学习
1. Recommended systems 推荐系统

#Also talks about : Practical advice for applying learning algorithms.           //carpenter 木匠
***


### **SUPERVISED LEARNING** % "right answers" given
#Definition: We give the algorithm a dataset,in which the "right answers" were given.

## 1._Regression_:(回归问题)

_we're trying to predict a continuous valued output.我们想要预测连续的数值输出。_

_**(a scalar value,as a continuous value number  标量或是连续值)**_
### *And the term regression refers to the fact that we're trying to  predict the sort of continuous values attribute.
### *"回归"这个术语是指我们设法预测连续值的属性。

## 2._Classification_:(分类问题)

### **we're trying to  predict a discrete valued output:zero or one.我们设法预测一个离散值输出：0或1**

### #sometimes, you can have more than two  possible values for the output.有时你也有两个以上的可能的输出值。

_It's a learning algorithm that can deal with , not just two or five features , but infinite number of features. But it turns out that for some learning problems , what you really want is not to use , like , three or five features , an infinite number of attributes,so that your learning algorithm has lots of attributes of features or cues with which to make those predictions._

So how do you deal with an infinite number of features?

那么如何来处理无穷多的特征呢？

How do you even store an infinite number of things on the computer **_When your computer is gonna run out of memory_**?

如何在计算机中存储无穷多数量的事物，**因为你的计算机内存可能溢出**？


