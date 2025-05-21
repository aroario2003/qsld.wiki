<div align="center">

# QSLD wiki

</div>

## Introduction

This wiki is for people who really want to learn about quantum computing and are willing to read walls of text in order to do so. If you do not want to read walls text, please leave this page and go to the `examples/` directory and use those in order to have a more hands on experience with this library. However, for the people who are willing to do so, welcome and enjoy reading and learning while still having a hands on experience with the library. This document serves as documentation for this library primarily but also as a general introduction and somewhat of a deep dive into the technical aspects of quantum computing and simulating it, as well as a well structured and detailed set of notes for myself. Throughout this wiki, I will explain most if not all of the code within the codebase of this library in order for you the user to gain a better understanding of the software you are using in your own project possibly. If you do not know the first thing about computer science and you are here, I do not recommend trying to use D as your first programming language, nor trying to use this library without understanding a single thing, this is not a document about the basics of computer science and I will not be explaining any concepts related to the topic in this document. This library as you probably already know is written in the D programming langauge, if you do not understand this language, be sure to refer to their documentation on the syntax and semantics of the language at [dlang.org](https://dlang.org) throughout reading in order to gain a better understanding of what my code is doing. If you already know D to some extent, then you are all set on the programming side of things. However, if you have no idea what quantum computing even is, please watch some videos or read some articles to gain a better understanding of what is going on throughout this document, without some background knowledge on the topic, I can assure you that you will probably get lost or misunderstand something at some point throughout. With all that being said, lets get started!

## What is Quantum Computing

Quantum Computing is a completely new paradigm of computation where instead of computing on software represented bits, you compute on particles which have the ability to act like bits. The fact that you compute on particles means that all computations on a qunatum computer follow the rules and equations of quantum mechanics. In quantum mechanics, every particle has a wave function which defines its possible states at a given point in time. This wave function can be evolved over time using an equation called the Schrodinger equation. The wave function in quantum computing represents a superposition of states which grows with an increasing number of particles. Specifically, if you have n particles in a system the number of states in superposition is equal to $`2^n`$. This means that if I have 2 particles their are 4 possible states in superposiition. Many different kinds of particles can be used in quantum computation, however, the details of which partiles are being used and how they affect the system overall is not important for the purposes of simulation. An important distinction should be made between classical computers and quantum computers, a quantum computer cannot do many or most of the things that a classical can, it can only achieve significant speedups in a very specific set of hard problems and algorithms. However, a quantum computer will never be able to run an operating system or run the entire web as we know it. These types of tasks are classical at heart and would suffer from significant slow downs or even be impossible to implement on quantum computers. 

## The Qubit

As I assume you already know, a classical computer uses bits to do computation, these bits can be either 0 or 1 and nothing else. A quantum computer uses a quantum bit or qubit which is like a bit in that it can be 0 or 1 but it can also be a combination of both. This concept of having a qubit in a combination of 0 and 1 with both states having some probability of being the final result is called **superposition**, this is what makes up the afforementioned wave function. The two basis states of a qubit or 0 and 1 are represented as 2 dimensional vectors whose indices represent the number of the state. So if a 1 is at index 0 in a 2 dimensional vector representing a qubit state, then the state of that qubit is said to be 0. The notation for these vectors in quantum computing is different to that of regular linear algebra. For example, the notation for a 0 state in quantum computing is denoted:

<div align="center">

$`\ket{0} = \begin{pmatrix} 1 & 0 \end{pmatrix}`$

</div>

This notation with the straight line and then some numbers and then an angled bracket is called a **ket**, their is a counterpart to the ket called a **bra** and both of them together make up **bra-ket** notation. The bra will be important later and does have an important mathematical meaning, however, that is overly complex for our current understanding. As you can also see from the example above, their is a one in the zeroeth index of the vector and that represents "ket 0", this is the standard verbal formalism for speaking about qubit states. 

Going back to the idea of particles being used as qubits, the basis states $`\ket{0}`$ and $`\ket{1}`$ are said to be in the **computational basis**. This is because when speaking of particles instead of referring to the basis states in terms of 0 and/or 1, we commonly talk about spin. To translate, a particle can be either spinning up or spinning down or in a superposition of both. This represents the same idea as the computational basis but now in what is referred to as the **spin basis**. The idea of a basis will come up many times throughout this document, a basis can be defined as a specific chosen representation of a system which can be changed based on context.

## The Wave Function

Every quantum system has a wave function which defines how it will evolve over time. This wave function is typically denoted by the greek letter psi ($`\Psi`$) which is a complex valued vector of probability amplitudes. Now what I just wrote might sound like gibberish, so lets break it down, the term __complex valued__ means that all of the values in the vector are complex numbers. These numbers typically takes the form a+bi, so each one has a real and imaginary component. If you do not know what an imaginary number is or how they work, please look them up and learn the basics because they will be important throughout this document. Now the term __probability amplitudes__ means that the elements within this vector define the amplitude of the wave at a given point. For example, the first element may define the first ridge or trough of the wave, if you can imagine that. However, these amplitudes are complex and can be negative, so you may ask and rightly so, how does this translate to probabilities. Well, in order to get the probability of a given state from its complex amplitude, you must take the complex numbers magnitude and square it. The notation for this is as follows:

<div align="center">

$`|\alpha|^{\; 2}`$

</div>

The magnitude is denoted by the vertical lines surrounding $`\alpha`$. The magnitude is typically taken, following the equation:

<div align="center">

$`|\alpha| = \sqrt{a^2 + b^2}`$

</div>

Once you square the value returned by that equation, you will get a real number which represents the probability of the given state. In addition, the probabilities in their real number form must add up to one at all times, this is defined mathematically as follows:

<div align="center">

$`|\alpha|^{\; 2} + |\beta|^{\; 2} = 1`$

</div>

This means that if I have two complex probability amplitudes in the state vector, their magnitudes squared must always add up to 1. This condition can be generalized to any number of probabilities, no matter how many you have, they must always add up to one. If at some point they do not, then you did something wrong at some point during computation.

## Superposition

Formally, superpositon can be defined as a linear combination of basis states with some complex probability amplitude associated with each one. The equation can be defined as follows:

<div align="center">

$`\ket{\Psi} = \alpha\ket{0} + \beta\ket{1}`$

</div>

This says that the basis state $`\ket{0}`$ has some complex probability amplitude $`\alpha`$  and the basis state $`\ket{1}`$ has some complex probability amplitude $`\beta`$. These two probabilities can be equal even though they have different notations for their probabilities in the equation, this will be important.

## Phase And Interference

In order for a quantum computer to get the correct answer, it must be able to amplify the probability of the correct final result and decrease the probability of the incorrect results. This is where interference enters the picture, Generally, when you have qubits in superposition their individual wave functions interact either constructively (constructive interference) or destructively (destructive interference). When two waves interact constructively, their probability amplitudes multiply to get bigger, therefore making the real numbered probability bigger. When two waves interfere destructively, their amplitudes will multiply to cancel out or get smaller, therefore making the real numbered probabilities smaller.

However, just having two waves interfere naturally may not be what you want and you may want to manipulate how they interfere. This is what phase allows you to do to some degree. A phase shift in terms of a continuous wave means that you shift the ridges and troughs in the wave in some direction in order to cause a different kind of interference between parts of the waves. Phase in mathematicaly terms in represented as an exponential and is generally described as a rotation around in the unit circle in radians. The formal mathematical notation is $`e^{i\theta}`$. This will also be very important.

## Quantum Gates

Just like in classical computation, in quantum computation their are gates called quantum gates which act on qubits in order to manipulate them into states which will eventually give the correct answer to some problem. These quantum gates unlike in classical computation are defined by matrices and these are matrices are called unitary. These unitary matrices are called such because they perserve the probabilities within the state vector of the quantum system. That is, no matter how many you apply to the state vector $`\Psi`$, the normalization condition:

$`|\alpha|^{\; 2} + |\beta|^{\; 2} = 1`$

will remain true. This allows for the state vector to be manipulated over and over again without violating the normalization condition. There are different kinds of quantum gates, some that act on one qubit and others that act on two or more qubits. As you will learn later, the one qubit gates can be made to act on multiple qubits at a time by using different techniques mathematically. We will discuss each gate and what it does in the next sections.

### The Hadamard Gate

The hadamard gate is the most fundamental quantum gate, it is the gate that puts the state vector into superposition by distributing an equal probability amplitude over all possible states in the state vector. The hadamard gate matrix looks like:

```math
H = \frac{1}{\sqrt{2}}
    \begin{bmatrix}
    1 & 1\\
    1 & -1
    \end{bmatrix}
```

This distributes the probability amplitude $`\frac{1}{\sqrt{2}} + 0i`$ over all states of the system. In general, applying the hadamard gate to every qubit in a system puts it into an equal superposition over all states. The resulting state from a hadamard gate in a single qubit system can be defined mathematically as:

$`\ket{\Psi} = \frac{1}{\sqrt{2}}(\ket{0} + \ket{1})`$

To fully show the effects of the hadamard gate and how to use it in the simulator, lets look at a code example (This can also be found as the first example in the `examples/` directory):

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(1);
    qc.hadamard(0);
    writeln(qc.state.elems);
}
```

Before we get to the result of this code, lets break down what it's doing, first we import some libraries, the first of which is for writting to the stdout and then we import the most important thing, the `QuantumCircuit` object which is what defines most of the quantum system and gates which can be applied. After that, we initialize a `QuantumCircuit` object with one qubit, this means that their will be two possible states in the system and the state vector should be of length two. Then we apply a hadamard gate to the first and only qubit in the system. After that we write out the state vector by accessing an internal array of the complex valued probability amplitudes. The output of the code is: `[0.707107+0i, 0.707107+0i]`, this signifies that the hadamard was applied to both basis states of the system with an equal probability distribution because the magnitude squared of 0.707...+0i is 0.5..., which adds up to one, which satisfies the normalization condition.

### The Pauli-x Gate

The pauli-x gate is also known as the NOT gate, which is something that you probably recognize from classical computers. This means that the pauli-x gate flips the qubit state, so if the current state is $`\ket{0}`$ it will become $`\ket{1}`$ and vice versa. Its matrix is the following:

```math
X = \begin{bmatrix}
    0 & 1\\
    1 & 0
    \end{bmatrix}
```

We can see the effect of the gate if we apply the pauli-x gate to qubit 0 in a 2 qubit system starting in the state $`\ket{00}`$. If we think about this logically, given that the simulator uses little-endian bit ordering, that is the least significant bit (LSB) is on the right, then we can assume that the final result will be the system ending up in the $`\ket{01}`$ state. Lets see if it's true!

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2);
    writeln("Initial state: ", qc.state.elems);
    qc.pauli_x(0);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
//
// Initial state: [1+0i, 0+0i, 0+0i, 0+0i]
// Resulting state: [0+0i, 1+0i, 0+0i, 0+0i]
```

The order of basis states in a 2 qubit quantum system go in the same order as counting in the binary system, that is $`\ket{00}, \ket{01}, \ket{10}, \ket{11}`$, and the output array follows the same order from left to right, so as we can see the intial state was 100% $`\ket{00}`$ and the result was 100% the $`\ket{01}`$ state. This clearly shows the effect of the pauli-x gate. 
