## Index
1. [Intelligent chatbot using HMMs](#intelligent-chatbot-using-hmms)
1. [Extreme Incremental Modeling (ArcosSan method)](#extreme-incremental-modeling-arcossan-method)

---

## Intelligent chatbot using HMMs

The problem with chatbots is that they don't know what they are talking about. They also don't know what ideas they need to transmit. But that is possible!

What if we create a huge HMM whose states are "ideas", and whose samples are sentences? Each state would contain an idea, like:  
State 1: "I want something to drink"   
State 2: "I want to sleep"  
State 3: "You can find something to drink at the coffee shop"

And each of those states (ideas) would generate different samples (sentences):  
State 1 > Sentence 1: "I want something to drink" with probability 0.01  
State 1 > Sentence 2: "I want some water" with probability 0.02  
State 1 > Sentence 3: "I want a coke" with probability 0.05  
Etc  

The variability of natural language is huge, but if we focus on a particular field (a chatbot with a specific task) and reduce variability with the typical text processing pipeline, this may be doable!

Once the HMM is trained, another model would be necessary in order to link ideas. For example, the chatbot needs to know that a correct answer to State 1 is State 3.

---

## Extreme Incremental Modeling (ArcosSan method)

This is a crazy idea I want to try as soon as possible :smiley:  
It is inspired in bayesian networks and similar approaches.

When using machine learning, we usually create a set of features and throw them to a model. But I find that method quite ineffective for some projects for several reasons:
- We usually don't give the model explicit information about feature relationship, even when we know it.
- We often input as much information as possible. But most of the time, we are just increasing the noise in the input.
- Interpretability. It is usually very difficult (or just impossible) to perfectly understand what's going on in our model. So we loose the ability to understand the complete pipeline!
- This way of working does not encourage the data scientist to better (deeper) understand the problem at hand.

So, I propose the following modeling method:
1. 
---
