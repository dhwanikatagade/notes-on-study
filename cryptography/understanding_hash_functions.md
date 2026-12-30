---
layout: default
---

# Understanding Secure Hash Functions
- Desired properties of hash functions
  - Known attacks resistance 
  - Collision resistance
  - Completeness
  - Diffusion
  - Strict Avalanche Criterion
- Types of hash function attacks
  - Collision Attack
    - A hash collision is when two different inputs (pre-images) generate the same hash value
      - $H(m_1) = H(m_2) \text{ where } m_1 \neq m_2$
    - A hash collision attack tries to find such pre-images to compromise some algorithm that does not expect a collision
    - The feasibility of a collision attack depends on the complexity of finding a suitable collision
      - For a $b$ bit hash function, the complexity of finding a collision is $O(2^{\frac{b}{2}})$
      - This derives from the Birthday Paradox
        - Intuitively the probability of finding a birthday clash in a group of people might seem to be not very high
        - But mathematically it needs only 23 people for there to be a 50% chance of a clash
        - At 40 people this is around 89% and at 60 people this is close to 100%
        - As the number of people increases, the possible number of pairs that could have a clash increases multi fold
      - The generic probability calculations for the above conclusions
        - The experiment is to calculate $n$ random hash values where $N$ is the maximum number of distinct hash values
          - Here in general, $N = 2^b$ where $b$ is the number of bits in the hash
          - If $N = 2^b$, then $2^{\frac{b}{2}} = \sqrt{N}$
          - For $n=\sqrt{N}$ random hash generations, the probability of a collision is a constant not dependent on $N$
        - The probability of finding no collisions after $n$ random selections from $N$ possible values is
          - $\displaystyle P(no collision) = \prod_{i=0}^{n-1} \left(1-\dfrac{i}{N}\right)$
            - The probability of no collision when only $1$ hash value is randomly generated is $1$
            - When 2 are randomly generated then it is $(1) (1-\dfrac{1}{N})$
            - When 3 are randomly generated then it is $(1) (1-\dfrac{1}{N}) (1-\dfrac{2}{N})$
          - The expression for probability of finding no collisions can be expanded as follows
            - $$
                \begin{align*}
                \displaystyle
                &\text{Let}\\
                P(no collision) &= \prod_{i=0}^{n-1} \left(1-\dfrac{i}{N}\right)\\
                &\text{Taking natural log of both sides}\\
                \ln(P(no collision)) &= \ln \left(\prod_{i=0}^{n-1} \left(1-\dfrac{i}{N}\right)\right)\\
                &= \sum_{i=0}^{n-1} \ln \left(1-\dfrac{i}{N}\right)\\
                &\text{Using Taylor expansion for} \ln(1-x) = -x - \frac{x^2}{2} - \frac{x^3}{3} - ...\\
                &= -\sum_{i=0}^{n-1} \frac{i}{N} -\sum_{i=0}^{n-1} \frac{i^2}{2N^2} -\sum_{i=0}^{n-1} \frac{i^3}{3N^3} -...\\
                &= -\frac{n(n-1)}{N \cdot 2} -\frac{n(n-1)(2n-1)}{2N^2 \cdot 6} -\frac{n^2(n-1)^2}{3N^3 \cdot 4} -...\\
                &\text{Exponentiating both sides}\\
                P(no collision) &= e^\left(-\dfrac{n(n-1)}{N \cdot 2} -\dfrac{n(n-1)(2n-1)}{2N^2 \cdot 6} -...\right)
                \end{align*}
              $$
          - In general if $\dfrac{n^3}{N^2}\ll1$, then the above expression can be approximated by the following
            - $\displaystyle P(no collision) \approx e^{-\left(\dfrac{n(n-1)}{2N}\right)}$
            - The higher order, $O(\dfrac{n^3}{N^2})$ and above terms of the power can be ignored
            - Because of the condition $\dfrac{n^3}{N^2}\ll1$, the relative error of approximation will be small
            - If $n=\sqrt{N}$, for a 32 bit hash $\dfrac{n^3}{N^2} \approx 0.000015259$ and for 256 bit hash $\approx 2.94 \times 10^{-39}$
          - If $\dfrac{n^2}{N} = O(1)$, then as $N \to \infty$, the relative error of approximation $\to 0$, even if $\dfrac{n^3}{N^2}\not\ll1$
            - Because $\dfrac{n^2}{N} = O(1)$, $n$ grows in proportion to $\sqrt{N}$, as $N \to \infty$
            - This is the condition for the probability to converge towards a constant value between $0$ and $1$
            - Let $n = c \sqrt{N}$, for some $c > 0$
            - The asymptotic analysis of the natural log of the probability of no collision is as follows
            - $\displaystyle \ln(P(no collision)) = -\frac{n(n-1)}{2N} -\frac{n(n-1)(2n-1)}{12N^2} -...$
            - $$
              \begin{align*}
              \displaystyle
              &\text{The first term's asymptotic analysis gives a constant limit}\\
              \lim_{N \to \infty} -\frac{n(n-1)}{2N} &= \lim_{N \to \infty} -\frac{c^2 N}{2N} + \lim_{N \to \infty} \frac{c \sqrt{N}}{2N}\\
              &= -\frac{c^2}{2} + 0\\
              &= -\frac{c^2}{2}
              \end{align*}
              $$
            - $$
              \begin{align*}
              \displaystyle
              &\text{The second term's asymptotic analysis tends to zero}\\
              \lim_{N \to \infty} -\frac{n(n-1)(2n-1)}{12N^2} &= \lim_{N \to \infty} -\frac{2n^3-3n^2+n}{12N^2}\\
              &= \lim_{N \to \infty} [-\frac{c^3}{6\sqrt{N}} + \frac{c^2}{4N} + \frac{c}{12N^{\frac{3}{2}}}]\\
              &= 0
              \end{align*}
              $$
            - If $\dfrac{n^2}{N} = O(1)$, then as $N \to \infty$, the probability of finding a collision becomes
              - $P(collision) = 1-e^{-\frac{c^2}{2}} = 1-e^{-\frac{n^2}{2N}}$ where $c=\frac{n}{\sqrt{N}}$
              - Specifically if $c=1$, that is $n=\sqrt{N}$, then $P(collision) = 1-e^{-\frac{1}{2}} = 0.3935$, that is around 39%
        - If $n \ll \sqrt{N}$, then the probability of collisions is very low
          - $$
            \begin{align*}
            \displaystyle
            n \ll \sqrt{N} &\implies n^2 \ll N\\
            &\implies \lim_{N \to \infty} \frac{n^2}{N} = 0\\
            &\implies \lim_{N \to \infty} \frac{n^2}{2N} = 0\\
            &\text{Taking limits on approximate probability of collision}\\
            \lim_{N \to \infty} P(collision) &\approx 1-\lim_{N \to \infty} e^{-\dfrac{n^2}{2N}}\\
            &\approx 1-e^{-0}\\
            &\approx 0
            \end{align*}
            $$
        - Similarly if $n \gg \sqrt{N}$, then the probability of collisions is very high
          - $$
            \begin{align*}
            \displaystyle
            n \gg \sqrt{N} &\implies n^2 \gg N\\
            &\implies \lim_{N \to \infty} \frac{n^2}{N} = \infty\\
            &\implies \lim_{N \to \infty} \frac{n^2}{2N} = \infty\\
            &\text{Taking limits on approximate probability of collision}\\
            \lim_{N \to \infty} P(collision) &\approx 1-\lim_{N \to \infty} e^{-\dfrac{n^2}{2N}}\\
            &\approx 1-e^{-\infty}\\
            &\approx 1-0 \approx 1
            \end{align*}
            $$
    - Birthday Attack
      - A birthday attack is a generic collision attack that just exploits the probability mathematics of hash collisions
      - For a hash of $b$ bits, the theoretical collision resistance is of $\frac{b}{2}$ bits as explained above
      - This is useful where the attacker is free to select any two different pre-images that have the same hash value
        - This can be useful for an attack only if some algorithm assumes the pre-image to be the same if the hash is same
        - Usually the birthday attack is practically used in combination with other vulnerabilities of the hash function
        - A pure birthday attack alone, where two different random pre-images hash to the same value, is rarely useful
        - Even for a 128 bit hash, a raw birthday attack is computationally and storage wise infeasible
      - A birthday attack and its theoretical resistance limit is used for comparative analysis of other attacks and algorithms
        - A pure birthday attack is relevant as a benchmark for collision resistance of a hash function
        - Collision resistance is considered compromised if a collision attack better than the birthday attack is found
    - Identical-prefix collision attack
      - This is a constrained version of the collision attack where a common prefix $P$ has to be used
        - $H(P \mathbin{\Vert} C_1 \mathbin{\Vert} S) = H(P \mathbin{\Vert} C_2 \mathbin{\Vert} S)$
      - This is easier to calculate but still is less amenable for the use of an attack
      - It has to conform to formats and layouts of the common prefix and is not flexible enough
      - Formats like PDF and executables have potential for blocks that can hold seemingly random data
    - Chosen-prefix collision attack
      - This is utilised in scenarios where the attacker is free to carefully construct two distinct pre-images
      - The attacker can chose two distinct prefixes $P_1$ and $P_2$ such that
        - $H(P_1 \mathbin{\Vert} S_1) = H(P_2 \mathbin{\Vert} S_2)$
        - Here $P_1 \neq P_2$, and they can be constructed with conflicting meaning to serve the purpose for a useful attack
        - $S_1$ and $S_2$ are carefully constructed to make the hashes collide
        - Some algorithmic weakness of the hash is exploited to make the collisions possible
      - Practical collision constructions are known for MD5 and SHA-1, which are based on the Merkle–Damgård construction
        - In 2008, researchers were able to create a rogue CA certificate from the digital signature on a real certificate
          - They were able to create two TBSCertificate portions of X.509 certificates that hash to the same value
          - As the hash collided, the signature on the hash for the valid certificate remained valid for the fake one too
  - Pre-image Attack
  - Second Pre-image Attack
  - Length extension attack
  - Chosen-Prefix Collision Attack
  - Side-Channel Attack
  - Brute-Force & Dictionary Attacks
  - Rainbow Table Attack
  - TODO
- Attack defense techniques
  - HMAC
  - Salt and pepper
  - Key stretching / slow hash functions
  - Constant-time comparison

- how completeness and the Strict Avalanche Criterion (SAC) are mathematically tested
- SHA-2 family of hash functions
  - Merkle–Damgård construction
- Keccak family of hash functions
  - Sponge construction
  - 
- BLAKE family of hash functions
  - TODO
- RIPEMD hash function
  - TODO




### References:
1. [Collision Attack](https://en.wikipedia.org/wiki/Collision_attack)
1. [Birthday Attack](https://en.wikipedia.org/wiki/Birthday_attack)
1. [MD5 considered harmful today](https://marc-stevens.nl/research/hashclash/rogue-ca/)
1. [Hash Collisions in Practice](https://havenmessenger.com/blog/posts/hash-collision-attacks-explained/)
1. [Announcing the first SHA1 collision](https://security.googleblog.com/2017/02/announcing-first-sha1-collision.html)
1. [First practical collisions that hit both MD5 and SHA-1](https://freenode.net/article/first-practical-collisions-that-hit-both-md5-and-sha-1)
1. [How a chosen prefix collision is more useful than a standard collision](https://crypto.stackexchange.com/questions/76941/how-a-chosen-prefix-collision-is-more-useful-than-a-standard-collision-concernin)
1. []()
1. []()
1. []()
1. []()
1. []()
1. []()
1. []()
1. []()



https://en.wikipedia.org/wiki/Merkle%E2%80%93Damg%C3%A5rd_construction
https://en.wikipedia.org/wiki/Avalanche_effect
https://en.wikipedia.org/wiki/Length_extension_attack


https://zodl.com/lessons-from-the-history-of-attacks-on-secure-hash-functions/


https://marc-stevens.nl/research/hashclash/ChosenPrefixCollisions.html
https://www.marc-stevens.nl/research/

Chosen-prefix collisions for MD5 and applications
https://www.marc-stevens.nl/research/papers/IJACT12-StLdW.pdf


https://sha-mbles.github.io/


