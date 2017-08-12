# Short Name

Use Watson Conversation Slots to create a Chatbot Dialog that fills out entries in a pizza order.

# Short Description

The new Watson Conversation Slots feature allows the developer to create a complex dialog with a reduced number of nodes. Previously, adding entries for fields, such as the components of a pizza order, would require complex logic and a large number of nodes, depending on the number of fields. With slots we can define the fields in one dialog node and handle all of the logic in this single node.

# Offering Type

Cognitive

# Introduction
For those already familiar with the Watson Conversation service, you can create complex dialogs with
branching logic in order to guide the user through a conversation. One use case it to gather information to
fill out a form, create a profile, or create an order. This process used to be a bit cumbersome, as the number
of fields that are required increases, the number of dialog nodes increases, with branching, resets, and short-
circuits adding to the complexity.
The new Conversation Slots feature makes reduces this complexity, and speeds up developer time. The number of
dialog nodes required to fill out a form, profile, or order can often be reduced to a single node. In this journey
we use the example of ordering a pizza with a chatbot. The single node required for the order demonstrates both required and optional slots, as well as handlers for input that is not designated with a slot. Have a look at this
helpful feature and discover ways to improve your Watson Conversation dialogs.


# Author
by Scott D'Angelo

# Code
https://github.com/IBM/watson-conversation-slots-intro

# Demo
N/A

# Video

https://youtu.be/6QlAnqSiWvo

# Overview

In this developer journey, we'll create a simple chatbot with node.js and Watson conversation. There will be only a thin application layer which provides the bare bones of a basic chatbot, with all of the logic pushed into Watson 
Conversation thanks to the new Slots feature. The chatbot will take a pizza order, filling in Slots for the various information required. A similar approach could be used for a user profile or other online form.

When the reader has completed this journey, they will understand how to:
* Create a simple chatbot using node.js and Watson Conversation
* Use Watson Conversation Slots to fill out required data 
* Use Conversation Slots handlers to take care of conversation flow that does not fit into slots

# Flow

![](https://github.com/IBM/watson-conversation-slots-intro/blob/master/doc/source/images/slotsFlow.png)

1. User Sends dialog to Cloud based node.js application
2. Application interacts with Watson Conversation and uses Slots
3. Replies from Watson Conversation are returned to user via Application.

# Included Components
* Watson Conversation: Create a chatbot with a program that conducts a conversation via auditory or textual methods.
* Cloud Foundry: Build, deploy, and run applications on an open source cloud platform.

# Featured Technologies
* [Cognitive](https://developer.ibm.com/watson/) Watson is a cognitive technology that can think like a human.
* [Node.js](https://nodejs.org/en/) An asynchronous event driven JavaScript runtime, designed to build scalable applications.
* Platform as a Service: A platform for Cloud services making it easy to develop, deploy, and manage applications by abstracting the complexity of maintaining the infrastructure required to carry out these activities.

# Links
* [Building a Dialog with Watson Conversation](https://console.bluemix.net/docs/services/conversation/dialog-build.html#dialog-build) Documentation detailing how to build a conversation dialog, including the use of Slots.

# Blog


