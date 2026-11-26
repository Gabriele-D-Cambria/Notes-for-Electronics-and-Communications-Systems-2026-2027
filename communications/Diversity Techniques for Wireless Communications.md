---
title: Diversity Techniques for Wireless Communications
---

# 1. Index

<!--toc:start-->

- [1. Index](#1-index)
- [2. Diversity Techniques for Wireless Communications](#2-diversity-techniques-for-wireless-communications)
  - [2.1. Different Types of Diversity](#21-different-types-of-diversity)
  - [2.2. Channel Coding](#22-channel-coding)
  - [2.3. Data Retransmission](#23-data-retransmission)
  - [2.4. Channel Capacity](#24-channel-capacity)
  - [2.5. Linear Algebraic Codes](#25-linear-algebraic-codes)
    - [2.5.1. Block Codes](#251-block-codes)
      - [2.5.1.1. Single Parity Check](#2511-single-parity-check)
      - [2.5.1.2. Repetition Codes](#2512-repetition-codes)
  - [2.6. Hamming Distance](#26-hamming-distance)
  - [2.7. Convolutional Codes](#27-convolutional-codes)
    - [2.7.1. Encoding Convolutional Codes](#271-encoding-convolutional-codes)
      - [2.7.1.1. Trellis Diagram](#2711-trellis-diagram)
    - [2.7.2. Decoding Convolutional Codes](#272-decoding-convolutional-codes)
      - [2.7.2.1. Viterbi Algorithm](#2721-viterbi-algorithm)
  - [2.8. Interleaving](#28-interleaving)
  - [2.9. Turbo Codes and LDPC](#29-turbo-codes-and-ldpc)
  <!--toc:end-->

# 2. Diversity Techniques for Wireless Communications

We saw how properly synchronized OFDM with a sufficient cyclic
prefix handles frequency selectivity and inter-symbol interference
in wireless channels.

However, since for nearly static channels equalization
is performed _per sub-carrier_, the **fading** remains.

$$
\begin{align*}
  R[n] &= H[n] \cdot S[n] + W[n] \\
  X[n] &= \frac{R[n]}{H[n]} = S[n] + \frac{W[n]}{H[n]}
\end{align*}
$$

The noise term still is a **Random Variable** and the **fading** is still present
in the received signal.

In wireless communications, **deep fades** are the critical reliability
events.

A deep fade is a channel state where the received signal power is
very low, and the probability of failing to decode
the transmitted signal is _non-negligible_.

Rayleigh fading is a **deep fade** channel model.

<!-- TODO: add the figure of Rayleigh fading -->

<img class="" src="./images/diversity/rayleigh-fading.png"
      alt="Rayleigh Fading">

Diversity techniques are used to migrate the effects of fading,
improving the reliability of wireless communications.

For example, instead of using _one RX antenna_, we could
use _two RX antennas_, selecting at each instant the antenna
with the best Power Gain $G$.

In fact, the probability of error per antenna is still the same
value $p$, however, the probability of error with two antennas is
$p^2$, or more in general $P_e = p^N$, where $N$ is the number of
antennas.

## 2.1. Different Types of Diversity

**Diversity** requires multiple uncorrelated useful observations of the same
information to improve the reliability of the received signal.

There are several types of diversity techniques, including:

- **Time Diversity**: Transmitting the same information at different time
  instances to combat time-varying fading. We put focus on the _Coherence Time_
  $T_c$ of the channel.
- **Frequency Diversity**: Transmitting the same information over different
  frequency bands to combat frequency-selective fading. We put focus on the
  _Coherence Bandwidth_ $B_c$ of the channel.
- **Spatial Diversity**: Using multiple antennas at the transmitter and/or
  receiver to combat fading. We put focus on the _Spatial Correlation_ of the
  channel.

## 2.2. Channel Coding

The main idea of channel coding was formalized by _Claude Shannon_ in 1948.

Channel coding introduces **redundancy** by mapping $k$ informative bits on
$n > k$ coded bits to either **detect** or **correct** transmission errors.

Redundancy is measured by the **code rate**:

$$
R_C = \frac{k}{n} < 1
$$

Channel codes have been initially studied for AWGN transmissions,
but they are also effective in fading channels, since we can exploit them
when coded bits span sufficiently different channel realizations.

> [!NOTE]
> The redundancy is introduced as the last step of the transmitter and the receiver
> decodes the received signal as the first step.
>
> In some coding schemes, the receiver can also _detect the presence of errors_
> in the received signal, and in others it can also _correct them_.

## 2.3. Data Retransmission

The **Automatic Repeat Request (ARQ)** protocol is a time diversity technique,
in which the receiver requests the retransmission of a packet if it is received
with errors, through a `NACK` message.

This takes advantage of the fact that the channel may change between transmissions,
potentially improving the chances of successful reception on subsequent attempts,
in particular if the time between the two transmissions $T_{gap} \ge T_c$ (however,
this is not always the case).

However, ARQ is not suited for real-time applications, since it introduces
a _variable delay_ in the communication.

## 2.4. Channel Capacity

For AWGN channels of bandwidth $B$, under an average power constraint $P$ and
noise with power $P_n$, _Shannon_ proved that the **Channel Capacity** is:

$$
C = B \cdot \log_2 \left( 1 + \frac{P}{P_n} \right) \quad [\text{bits/s}]
$$

Furthermore, for any information rate $R_b < C$, and any $\varepsilon > 0$, there
exists a coding scheme with _sufficiently long blocks_ such that the **block error
probability** $P_e < \varepsilon$.

On the other hand, if $R_b > C$, than the error probability **cannot be made arbitrarily
small**.

## 2.5. Linear Algebraic Codes

**Linear Algebraic Codes** are the most used type of codes:

- Block Codes
- Convolutional Codes

We consider _binary linear codes_ over $GF(2)$, which is the _Galois Field_ of
two elements $\Set{0, 1}$.

The $+$ operation is defined as a `XOR`, and the $\times$ operation is defined
as a `AND`.

### 2.5.1. Block Codes

Most of the times, **block codes** are used in **systematic form**, meaning
that the $n$ bit coded word is formed by $k$ **information bits** followed by
$n-k$ **parity bits**.

Thus, the encoder can be represented by the **Generator Matrix** $G$:

$$
d = uG \qquad G = [I_k | P] \qquad d = [u | p]
$$

Where $P$ is the _parity matrix_ and $I_k$ is the $k \times k$ identity matrix.

> [!NOTE]
> Since the input word $u$ contains $k$ bits, the possible codewords are $2^k$.

Block Codes are typically used for **error detection** and **error correction**.

#### 2.5.1.1. Single Parity Check

The easiest technique for **error detection** is **Single Parity Check (SPC)**.

In this technique, given the word $u$ of $k$ information bits, we add a single
parity bit $p$ to form the codeword $d = [u | p]$, with size $n = k + 1$.

rity bit is computed as the `XOR` of all information bits.

$$
d = uG = \left[u \middle\vert \displaystyle\sum_{i=0}^{k-1} u_i \right] \qquad
G = [I_k | 1]
$$

This type of technique can detect **an odd number of bit errors**, but it cannot
correct them.

#### 2.5.1.2. Repetition Codes

It is the simples **error correction** technique, in which each information bit
is repeated $n = 2l + 1$ times.

For example, for $k = 1$ and $n=3$, we will have a repetition code
with $R_C = \frac{1}{3}$.

This code consists of $2^k = 2^1 = 2$ codewords:

$$
\begin{align*}
  u = 0 &\implies d = [0, 0, 0] \\
  u = 1 &\implies d = [1, 1, 1]
\end{align*}
$$

The Generator Matrix is:

$$
G = \begin{bmatrix}
  1 & 1 & 1
\end{bmatrix}
$$

The decoder uses **majority voting** to correct the received codeword $\hat{x}$:

$$
\begin{aligned}
  \hat{x} &= \begin{rcases}
    \begin{matrix}
      0 & 0 & 0 \\
      0 & 0 & 1 \\
      0 & 1 & 0 \\
      1 & 0 & 0
    \end{matrix}
  \end{rcases} \to \hat{d} = \begin{bmatrix}
    0 & 0 & 0
  \end{bmatrix} \to \hat{u} = 0 \\
\hat{x} &= \begin{rcases}
  \begin{matrix}
    1 & 1 & 1 \\
    1 & 1 & 0 \\
    1 & 0 & 1 \\
    0 & 1 & 1
  \end{matrix}
\end{rcases} \to \hat{d} = \begin{bmatrix}
  1 & 1 & 1
\end{bmatrix} \to \hat{u} = 1
\end{aligned}
$$

As we can see, in this case the code is capable of correcting **one bit error**.

## 2.6. Hamming Distance

The _Hamming Distance_ counts the bit positions in which two words differ,

In general, if the hamming distance between two codewords is $d_H$, then the
code can:

- **Detect** up to $d_H - 1$ errors
- **Correct** up to $\left\lfloor \frac{d_H - 1}{2} \right\rfloor$ errors.

## 2.7. Convolutional Codes

**Convolutional codes** change how redundancy is generated.

In this type of codes, the encoder has a **memory** of $m$ bits, and the output
depends on the current input bit and **the previous input bits**.

The constraint length $L$ describes the length of the encoding window.

<div class="grid2">
<div class="">

In the example on the right, $k = 1$ and $n = 2$, which means that we have
two parallel binary filters that implement convolution over $GF(2)$ using
`XOR` operations.

In this case, the code rate is $R_C = \frac{1}{2}$, and the constraint length
is $L = 3$: one current but and two (i.e., $L-1$) stored bits.

</div>
<div class="">
    <!-- TODO: add the figure of convolutional codes -->
<img class="80" src="./images/diversity/convolutional-code.png"
      alt="Convolutional Code">
</div>
</div>

### 2.7.1. Encoding Convolutional Codes

When we talk about convolutional codes, we often refer to them by
the values of $(k, n, L)$.

For example, a convolutional code $(2, 1, 3)$, has $k = 1$, $n = 2$, and $L = 3$.

Suppose we have also two **generator polynomials**:

$$
\begin{align*}
  g_1 &= \begin{bmatrix} 1 & 1 & 1 \end{bmatrix} \\
  g_2 &= \begin{bmatrix} 1 & 0 & 1 \end{bmatrix}
\end{align*}
$$

The code rate is $R_C = \frac{k}{n} = \frac{1}{2}$, and the encoder has
a memory of $m = L - 1 = 2$ bits.

The two output bits at step $i$ are computed as:

$$
\begin{CD}
{
  d_n^{(i)} = \sum_{j=0}^{2} g_n[j] \cdot u^{(i-j)}
} @>>>
\begin{align*}
  d_1^{(i)} &= u^{(i)} + u^{(i-1)} + u^{(i-2)} \\
  d_2^{(i)} &= u^{(i)} + u^{(i-2)}
\end{align*}
\end{CD}
$$

The total number of states in this kind of encoder is $2^m = 2^2 = 4$, and the
state at step $i$ is defined by:

- The input bit $u^{(i)}$
- The _state_ of the encoder, which is defined by the content of the memory
  cells of the shift register.

<!-- TODO: add the figure of convolutional codes -->

<img class="80" src="./images/diversity/convolutional-code-states.png"
      alt="Convolutional Code States">

#### 2.7.1.1. Trellis Diagram

The time evolution of the encoder can be captured by a **Trellis Diagram**, which
represents the _evolution of the encoder states_ as a **function of time**.

Each input sequence defines a path, starting from the **initial state**.

<figure class="">
<img class="" src="./images/diversity/convolutional-code-trellis.png"
      alt="Convolutional Code Trellis">
<figcaption>

The input sequence $u = [0\;1\;1\;1]$ defines the path highlighted in red.  
The output sequence is $d = [00\;11\;01\;10]$.

</figcaption>
</figure>

### 2.7.2. Decoding Convolutional Codes

After $N$ encoding steps, we will have $kN$ information bits mapped
to $nN$ coded bits.

The encoder memory link successive outputs, meaning that for the receiver to decode
it has to **select an entire sequence**, represented by a path in the trellis diagram.

With **independent bit errors** of common probability $p < \frac{1}{2}$, applying
_Maximum Likelihood (ML)_ decoding, the receiver will select the closest
of the $2^{kN}$ possible paths to the received sequence $\hat{x}$.

$$
  \hat{d} = \arg\min\limits_{d \in \mathcal{C}} d_H(\hat{x}, d)
$$

#### 2.7.2.1. Viterbi Algorithm

Until the discovery of the Viterbi Algorithm (VA) in 1967, the decoding
of convolutional codes was considered impractical, since the number of possible
paths grows exponentially with $N$.

This algorithm allows to find the **most likely path** without comparing
all complete paths.

The idea behind this algorithm is that when two paths reach the same trellis
node, only the one that best matches the received bits so far is kept, meaning
that the path has an **overall lower Hamming distance** to the received sequence.

For a fixed encoder, complexity grows linearly with the sequence length $N$.

<figure class="">
<img class="100" src="./images/diversity/convolutional-code-viterbi.png"
      alt="Convolutional Code Viterbi Algorithm">
<figcaption>

At the third step, the state is $11$, and the two sequences collapse in the
same node.

The two hamming distances are $0 + 0 + 1 = 1$ for the red one, and $2 + 1 + 1 =
4$ for the blue one.

For this reason, from that point on, the blue path is discarded, and the red
path is kept.

</figcaption>
</figure>

In general we have to follow **all paths**, not only two like in the image above.

In the end, we compare all the surviving paths and select the one with the
**minimum Hamming distance** to the received sequence.

## 2.8. Interleaving

Convolutional codes are mostly suitable for **memoryless channels with
random error events**.

However, a persistent _deep fade_ can cause a **burst of errors**, that is difficult
to correct.

To address this problem we use the **_interleaver_** and the **_deinterleaver_**.

The interleaver is a device that **reorder coded bits** before transmission,
and the _deinterleaver_ which reorders them back to their original order.

This way we **distribute the burst of errors** over multiple codewords,
allowing the decoder to correct them more easily.

Suppose we have to send a sequence of $16$ symbols:

$$
x = \Set{A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P}
$$

The interleaver allow us to transmit them in a different order, for example
we could group them in set of 4 symbols, and then proceed to transmit
them by columns:

$$
x' = \Set{
  \begin{array}{c:c:c:c}
    A & B & C & D \\
    E & F & G & H \\
    I & J & K & L \\
    M & N & O & P
  \end{array}
} \to \Set{ A, E, I, M, B, F, J, N, C, G, K, O, D, H, L, P }
$$

This way, if there is a deep fade that affects the first four symbols of
our signal:

- For $x$ it would affect $A, B, C, D$, which are consecutive symbols.
- For $x'$ it would affect $A, E, I, M$, which are spread over the sequence.

In particular, if we use a convolutional code with constraint length $L = 3$,
each codeword will be affected by at most one error, which can be corrected.

In general, the interleaver span is chosen relative to the channel coherence
time $T_c$, or coherence bandwidth $B_c$, to ensure that the errors are spread
over multiple codewords.

Of course, the usage of the interleaver introduces a **large latency**, since both
the transmitter and the receiver have to wait for the entire block of symbols before
being able to transmit or decode them.

Using a longer span will spread errors over more codewords, at the cost of
_additional buffering_ and _delay_.

## 2.9. Turbo Codes and LDPC

Shannon's Theorem shows that reliable communication is possible at any rate
below the channel capacity, supposing that we use sufficiently long codes.

However, practical codes must balance _reliability_, _decoding complexity_,
and _latency_.

For many years, a substantial gap remained between practical coding performance
and Shannon's theoretical limits.

A major breakthrough came in 1990s, with **Turbo Codes** and the rediscovery of
**Low-Density Parity-Check (LDPC) Codes**, whose iterative decoding enabled
_near-capacity performance_.

**Turbo Codes** use two encoders at the transmitter and two decoders at the receiver.

Suppose to have a rate $R = \frac{1}{3}$, which means that we have three different
channels:

1. The **signal itself** $d$, without encoding
2. The **encoded** signal $d_e$ from the first encoder
3. The **interleaved and encoded** $d_{ie}$ signal from the second encoder

Each encoder generates a string of _error-correction bits_ (_parity bits_) that
are transmitted along with the original data.

The transmitted signal is:

$$
x = [d\;d_e\;d_{ie}]
$$

With this _divide-and-conquer_ approach, it is able to outperform all previous
coding schemes.

The combination of coding and interleaving allow to boost the performance, in
particular when we combine different encoding orders, producing complementary
parity sequence.

When the turbo code is obtained by the receiver, the analog signal is
sampled and assigned a **real number** which indicates how likely it is that
the bit is a `0` or a `1`, in a scale from symmetric from $0$, which
indicates equal probability between `0` (negative values) and `1` (positive
values).

$$
\hat{y} = [ \hat{d}\;\hat{d}_e\;\hat{d}_{ie} ]
$$

Each decoder is that fed with:

- **Decoder 1**: the received signal $\hat{d}$ and $\hat{d}_e$
- **Decoder 2**: the received signal $\hat{d}$ after being **interleaved** and
  $\hat{d}_{ie}$

Each decoder that proceed to sum the values for each bit, exchanging this
confidence information repeatedly, producing the **confidence values** for each
bit. $c_1$ and $c_2$.

The decoded data is:

$$
  \hat{x} = \hat{d} + c_1 + c_2
$$

Coding each value as a `0` or `1` based on the sign of the sum.

Using two decoders and iteratively exchanging information, turbo codes
are able to resolve ambiguities.

Feedback in decoding circuit allows for multiple iterations, improving
further bit error performance.

<img class="" src="./images/diversity/turbo-codes-error-rates.png"
      alt="Turbo Codes Error Rate">

However, the iterative decoding process introduces a **large latency**,
considering also the presence of the _interleaver_.

In general, at any given SNR there is a trade-off between latency and
Quality of Service (QoS):

- **Small Block Sizes** $(K \sim 300\;\text{bits})$: Can be used for real-time voice
  (medium-high BER can be tolerated)
- **Mid Range Block Sizes** $(K \sim 4000\;\text{bits})$: Can be used for video
  playback (low BER)
- **Large Block Sizes** $(K \sim 16000\;\text{bits})$: Can be used for file
  transfer (very low BER)
