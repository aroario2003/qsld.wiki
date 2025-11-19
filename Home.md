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

However, just having two waves interfere naturally may not be what you want and you may want to manipulate how they interfere. This is what phase allows you to do to some degree. A phase shift in terms of a continuous wave means that you shift the ridges and troughs in the wave in some direction in order to cause a different kind of interference between parts of the waves. Their are two types of phase relative and global, which I will discuss in the proceeding sections. Phase in mathematical terms is represented as an exponential and is generally described as a rotation around the unit circle in radians. The formal mathematical notation is $`e^{i\theta}`$. This will also be very important.

### Global Phase

Global phase is the phase that can be factored out from the state of superposition because it makes no difference to the final result. Global phase is generally considered a part of any $`\ket{0}`$ state, the state must be all 0's in order for the global phase to be present in it. All the other states in superposition have a relative phase.

### Relative Phase

Relative phase is the phase that does make difference to the final result due to being applied to all other states execept the $`\ket{0}`$ state. If a relative phase is applied to any state in superposition the interference pattern of the wave function of the qubit will change and will affect how the computation finishes.  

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

If you would like to see more examples of the hadamard and try it yourself, refer to `examples/01_hadamard_example.d`.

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

If you would like to see more examples of the pauli-x gate and try it yourself, refer to `examples/02_pauli_x_example.d`.

### The Pauli-z Gate

You might be thinking that I skipped the pauli-y gate, however, their is a good reason for this that I will get to when I discuss the pauli-y gate next. The pauli-z gate performs a phase shift on the qubit(s) that it is applied to. This means that the alignment of the wave function is modified by some angle $`\theta`$ which represents how much the wave function of the given qubit will be displaced from the rest. However, only relative phase changes applied by the pauli-z gate make a difference to the final result. The pauli-z gate matrix take the following form:

```math
Z = \begin{bmatrix}
    1 & 0 \\
    0 & -1
    \end{bmatrix}
```

An example of using the pauli-z gate with QSLD would be:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2);
    writeln("Initial state: ", qc.state.elems);
    qc.pauli_z(0);
    writeln("Resulting state: ", qc.state.elems);
}
//Output:
// 
// Initial state: [1+0i, 0+0i, 0+0i, 0+0i]
// Resulting state: [1+0i, -0+0i, 0+0i, -0+0i]
```

As you can see the real values of the second and fourth state in the state vector have been turned negative. However, with just this code and state vector, the phase shift will not affect anything relating to the result. I will give more useful examples later on.

If you would like to see more examples of the pauli-z gate and try it yourself, refer to `examples/04_pauli_z_example.d`.

### The Pauli-y Gate

The pauli-y gate flips the value of a qubit and applies a phase shift, so it does what the pauli-x and pauli-z gate do together. The matrix for the pauli-y gate takes the following form:

```math
Y = \begin{bmatrix}
    0 & -i \\
    i & 0
    \end{bmatrix}
```

Using the pauli-y gate with QSLD would look as follows:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2);
    writeln("Initial state: ", qc.state.elems);
    qc.pauli_y(0);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
// 
// Initial state: [1+0i, 0+0i, 0+0i, 0+0i] 
// Resulting state: [0+0i, 0-1i, 0+0i, 0+0i]
```

As you can see above, it flips the qubit at index 0, makes the imaginary part of the complex number 1 and then takes the conjugate of the complex number related to the second state in the superposition. The conjugation of the complex number as well as making the imaginary part 1 is considered adding a phase to the second state in the superposition. You might be confused as to how I know that it flips the qubit at index 0, it is simple, the first state is 00 so the second state must be 01 as that is equialent to 1 in binary.

If you would like to see more examples of the pauli-y gate and try it yourself, refer to `examples/03_pauli_y_example.d`.

### The s Gate 

The s gate also called the $`\frac{\pi}{2}`$ gate, applies a phase of i to the $`\ket{1}`$ component of a qubit and leaving the $`\ket{0}`$ component unchanged. The matrix for the s gate takes the following form:

```math
S = \begin{bmatrix}
    1 & 0 \\
    0 & i
   \end{bmatrix}
```

Using the s gate in QSLD would look like:

```d 
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2, 1);
    writeln("Initial state: ", qc.state.elems);
    qc.s(0);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
//
// Initial state: [0+0i, 1+0i, 0+0i, 0+0i]
// Resulting state: [0+0i, 0+1i, 0+0i, 0+0i]
```

First, you can see we have introduced some new parameters to the `QuantumCircuit` object, the second parameter signifies the index of the state you would like to start on, so index 0 would be $`\ket{00}`$ (this is default), index 1 would be $`\ket{01}`$ so on an d so forth. Therefore, `QuantumCircuit qc = QuantumCircuit(2, 1);` says I want a 2 qubit system with starting state at index 1 which again is $`\ket{01}`$.

So, what is going on with the output of the circuit, well the system starts in state $`\ket{01}`$ and then we apply the s gate to qubit 0. The only state which has a 1 component on qubit 0 and has a non-zero amplitude is the $`\ket{01}`$ state so the phase of i is introduced to that state, which is signified by moving the 1 from the real part to the imaginary part of the complex number.

If you would like to see more examples of the s gate and try it yourself, refer to `examples/05_s_example.d`.

### The t gate

The t gate also called the $`\frac{\pi}{8}`$ gate, is similiar to the s gate in that it applies a certain phase to the $`\ket{1}`$ component of a qubit. Specifically, it applies a phase of $`e^{i\frac{\pi}{4}}`$ to the $`\ket{1}`$ component of a qubit. The matrix that represents the t gate, takes the following form:

```math
T = \begin{bmatrix}
    1 & 0 \\
    0 & e^{i\frac{\pi}{4}} 
    \end{bmatrix}
```

Using the t gate in QSLD would look like:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2, 1);
    writeln("Iniital state: ", qc.state.elems);
    qc.t(0);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
//
// Iniital state: [0+0i, 1+0i, 0+0i, 0+0i]
// Resulting state: [0+0i, 0.707107+0.707107i, 0+0i, 0+0i]
```

As you can see from above, an imaginary part was added to the complex number representing the amplitude for basis state $`\ket{01}`$. It is important to note that only global phase is affected when the s and t gate are applied in this specific example since it is so simple. When you start to combine gates, you will start to see the effects of relative phase which is what affects measurement results as discussed before. 

If you would like to see more examples of the t gate and try it yourself, refer to `examples/06_t_example.d`.

### The $`R_x`$ Gate

The $`R_x`$ gate rotates the qubit around the x-axis, this means that the orientation of a qubits spin will be rotated by some angle $`\theta`$ around the x-axis. This may not make much sense as of right now, in order to fully understand you need to understand the bloch sphere, which is the visual representation of a qubits state. I will explain what the bloch sphere is and how it works later on. However, the matrix which represents the $`R_x`$ gate takes the following form:

```math
R_x = \begin{bmatrix}
      \cos(\frac{\theta}{2}) & -i \sin(\frac{\theta}{2}) \\
      -i \sin(\frac{\theta}{2}) & \cos(\frac{\theta}{2})
      \end{bmatrix}
```

Using the $`R_x`$ gate in QSLD would look like:

```d
import std.stdio
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(1);
    writeln("Initial state: ", qc.state.elems);
    qc.rx(0, PI / 2);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
// Initial state: [1+0i, 0+0i]
// Resulting state: [0.707107+0i, 0-0.707107i]
```

As you can see above, the qubit is being rotated by $`\frac{\Pi}{2}`$, this is a 90 degree rotation about the x-axis. This means that the qubit attains a negative relative phase on the $`\ket{1}`$ state, this relative phase is why the qubit is now considered to be in the $`\ket{-i}`$ state. However, where did the i come from? Well that is partly a result of the matrix of the $`R_x`$ gate and the amount of rotation in this example. Since the qubit was only rotated 90 degrees then it wont end on the opposite end of the x-axis, instead it will end up on the negative end of y-axis which corresponds to the $`\ket{-i}`$ state. This explanation of the why the state is what it is will make more sense once the bloch sphere is explained.

If you would like to see more examples of the $`R_x`$ gate and try it yourself, refer to `examples/07_rx_example.d`.

### The $`R_y`$ Gate

The $`R_y`$ gate similiar to the $`R_x`$ gate, rotates a qubit by some angle $`\theta`$ around the y-axis. The matrix which represents the $`R_y`$ gate takes the following form:

```math
R_y = \begin{bmatrix}
      \cos(\frac{\theta}{2}) & - \sin(\frac{\theta}{2}) \\
      \sin(\frac{\theta}{2}) & \cos(\frac{\theta}{2})
      \end{bmatrix}
```

Using the $`R_y`$ gate in QSLD would look like:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(1);
    writeln("Initial state: ", qc.state.elems);
    qc.ry(0, PI / 2);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
// Initial state: [1+0i, 0+0i]
// Resulting state: [0.707107+0i, 0.707107+0i]
```

As you can see above the rotation by $`\frac{\Pi}{2}`$ results in an equal superpostion without any phase. This state of equal superpostion is also known as the $`\ket{+}`$ state on the bloch sphere.

If you would like to see more examples of the $`R_y`$ gate and try it yourself, refer to `examples/08_ry_example.d`.

### The $`R_z`$ Gate

The $`R_z`$ as you can already guess from previous explanations of the other rotation gates, rotates a qubit about the z-axis. The matrix for the $`R_z`$ gate takes the following form:

```math 
R_z = \begin{bmatrix}
      e^{-i\frac{\theta}{2}} & 0 \\
      0 & e^{i\frac{\theta}{2}}
      \end{bmatrix}
```

Using the $`R_z`$ gate in QSLD would look like:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(1);
    writeln("Initial state: ", qc.state.elems);
    qc.hadamard(0);
    qc.rz(0, PI);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
// Initial state: [1+0i, 0+0i]
// Resulting state: [-1.91662e-20-0.707107i, -1.91662e-20+0.707107i]
```

As you can see above we first put the qubit into the $`\ket{+}`$ state and then apply a rotation of $`\Pi`$ around the z-axis. The reason we must first put the qubit into superposition before applying the rotation is because first it shows how the $`R_z`$ gate can be useful and also it allows the gate to apply a relative phase between $`\ket{0}`$ and $`\ket{1}`$. The relative phase is shown in the difference in sign between the imaginary terms. We focus on the imaginary terms because the real parts of the complex numbers are essentially zero and negeligible.

If you would like to see more examples of the $`R_z`$ gate and try it yourself, refer to `examples/09_rz_example.d`.

## The Bloch Sphere

I would like to take a brief but important intermission from talking about gates, to talk about something that I mentioned multiple times in the rotation gate explanations, the bloch sphere. The bloch sphere is a 3d unit sphere which represents the state of a single qubit at any given moment throughout a circuit. The bloch sphere for the two states we discussed in rotation gate sections would look as follows:

$`\ket{-i}`$:

![-i state](assets/negative_i_bloch.png)

$`\ket{+}`$:

![plus state](assets/plus_state_bloch.png)

In both these images the axis defines which state the qubit is in. The yellow arrow, also called the **bloch vector** will not always be on the axis exactly. Sometimes, especially when a lot of relative phase is present, the bloch vector will be somewhere between the axes. The axes state correspondence is as follows: $`\ket{-i}`$ is on the negative end of the y-axis (the part going into the screen), $`\ket{+}`$ is on the positive x-axis, $`\ket{+i}`$ is on the positive y-axis and $`\ket{-}`$ is on the negative x-axis. The $`\ket{+i}`$ state represents a superposition with a phase of i on the state $`\ket{1}`$. On the other hand the $`\ket{-}`$ state represents a superposition with a negative phase on the state $`\ket{1}`$. 

### Multi Qubit Gates

### The CNOT Gate

The CNOT gate also known as the controlled-not gate, is somewhat similiar to the pauli-x gate in that it flips a bit from $`\ket{0}`$ to $`\ket{1}`$ or $`\ket{1}`$ to $`\ket{0}`$. However, the cnot gate is what is known as a controlled gate and therefore it takes two qubits as input and flips one only if the other is in the state $`\ket{1}`$. The qubit which controls the flip is known as the control qubit and the qubit that is flipped as a result of the state of the contorl is known as the target qubit. The CNOT gate is usually used to generate entanglement between two qubits. The CNOT gate has the following matrix:

```math
CNOT = \begin{bmatrix}
       1 & 0 & 0 & 0 \\
       0 & 1 & 0 & 0 \\
       0 & 0 & 0 & 1 \\
       0 & 0 & 1 & 0 
       \end{bmatrix}
```

As you can see this is very close to the identity matrix of dimension 4, however, the last two 1s are swapped, this is what flips the target qubit if the control qubit is in the state $`\ket{1}`$. Also, as you can see the matrix is now 4x4 instead of 2x2 because we have 4 possible basis states instead of 2, since the number of basis states increases as $`2^{N}`$ for N qubits and we have 2 qubits. You might ask, how does this matrix implement the conditional logic to say "if control = 0 then do nothing and if control = 1 then flip target". Well this is encoded in the structure of the matrix itself. The top half encodes the identity matrix which means that any basis state where the control is 0 (e.g. $`\ket{00}`$ and $`\ket{01}`$), the target will not be flipped. However, for any state where the control is 1 (e.g. $`\ket{10}`$ and $`\ket{11}`$) that corresponds to the bottom half which encodes the pauli-x gate, which means that the target will be flipped. Using the CNOT gate in QSLD would look like:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2);
    writeln("Intial state: ", qc.state.elems);
    qc.hadamard(0);
    writeln("Superpostion of qubit at index 0: ", qc.state.elems);
    qc.cnot(0, 1);
    writeln("Superposition after CNOT: ", qc.state.elems);
}
// Output:
// Intial state: [1+0i, 0+0i, 0+0i, 0+0i]
// Superpostion of qubit at index 0: [0.707107+0i, 0.707107+0i, 0+0i, 0+0i]
// Superposition after CNOT: [0.707107+0i, 0+0i, 0+0i, 0.707107+0i]
```
As you can see above, I first put the qubit at index 0 into superposition and then I apply a cnot which uses the qubit at index 0 as the control and the qubit at index 1 as the target. This means that because the qubit at index 0 is 1 in one of the basis states in the superpotion specifically $`\ket{01}`$ in little endian ordering, then the qubit at index 1 will be flipped which is what makes the amplitude swap from the second element in the state vector to the last element in the state vector.

If you would like to see more examples of the CNOT gate and try it yourself, refer to `examples/12_cnot_example.d`.

### The Swap Gate

The swap gate is another gate which takes two qubits as input but unlike the CNOT gate it does not use one qubit as the control and one as the target. Instead it swaps the two qubits in position so that other operations may be performed during the circuit. The matrix of the swap gate looks like the following:

```math
SWAP = \begin{bmatrix}
       1 & 0 & 0 & 0 \\
       0 & 0 & 1 & 0 \\
       0 & 1 & 0 & 0 \\
       0 & 0 & 0 & 1
       \end{bmatrix}
```

As you can see from the matrix form the gate will swap the state $`\ket{01}`$ with $`\ket{10}`$ and vice versa. This is because the 1s in the middle of the matrix have changed positions from where they are in the identity matrix to one position after or one position before. To use the swap gate in the qsld would look like:

```d
import std.stdio;
import quantum.pure_state.qc;

void main() {
    QuantumCircuit qc = QuantumCircuit(2, 1);
    writeln("Initial state: ", qc.state.elems);
    qc.swap(0, 1);
    writeln("Resulting state: ", qc.state.elems);
}
// Output:
// Initial state: [0+0i, 1+0i, 0+0i, 0+0i]
// Resulting state: [0+0i, 0+0i, 1+0i, 0+0i]
```

From the above we can see that the quantum circuit is initialized to the state $`\ket{01}`$ and then the swap gate is applied which causes the probability amplitude to jump to the $`\ket{10}`$.

