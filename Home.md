<div align="center">

# QSLD wiki

</div>

## Introduction

This wiki is for people who really want to learn about quantum computing and are willing to read walls of text in order to do so. If you do not want to read walls text, please leave this page and go to the `examples/` directory and use those in order to have a more hands on experience with this library. However, for the people who are willing to do so, welcome and enjoy reading and learning while still having a hands on experience with the library. This document serves as documentation for this library primarily but also as a general introduction and somewhat of a deep dive into the technical aspects of quantum computing and simulating it, as well as a well structured and detailed set of notes for myself. Throughout this wiki, I will explain most if not all of the code within the codebase of this library in order for you the user to gain a better understanding of the software you are using in your own project possibly. If you do not know the first thing about computer science and you are here, I do not recommend trying to use D as your first programming language, nor trying to use this library without understanding a single thing, this is not a document about the basics of computer science and I will not be explaining any concepts related to the topic in this document. This library as you probably already know is written in the D programming langauge, if you do not understand this language, be sure to refer to their documentation on the syntax and semantics of the language at [dlang.org](https://dlang.org) throughout reading in order to gain a better understanding of what my code is doing. If you already know D to some extent, then you are all set on the programming side of things. However, if you have no idea what quantum computing even is, please watch some videos or read some articles to gain a better understanding of what is going on throughout this document, without some background knowledge on the topic, I can assure you that you will probably get lost or misunderstand something at some point throughout. With all that being said, lets get started!

## The Qubit

As I assume you already know, a classical computer uses bits to do computation, these bits can be either 0 or 1 and nothing else. A quantum computer uses a quantum bit or qubit which is like a bit in that it can be 0 or 1 but it can also be a combination of both. This concept of having a qubit in a combination of 0 and 1 with both states having some probability of being the final result is called **superposition**. The two basis states of a qubit or 0 and 1 are represented as 2 dimensional vectors whose indices represent the number of the state. So if a 1 is at index 0 in a 2 dimensional vector representing a qubit state, then the state of that qubit is said to be 0. The notation for these vectors in quantum computing is different to that of regular linear algebra. For example, the notation for a 0 state in quantum computing is denoted:

<div align="center">

$`\ket{0} = \begin{pmatrix} 1 & 0 \end{pmatrix}`$

</div>

This notation with the straight line and then some numbers and then an angled bracket is called a **ket**, their is a counterpart to the ket called a **bra** and both of them together make up **bra-ket** notation. The bra will be important later and does have an important mathematical meaning, however, that is overly complex for our current understanding. 
