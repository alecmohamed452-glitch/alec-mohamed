# Alec Mohamed

I'm a third-year mathematics student at **Université de La Réunion**. Before that, I studied mathematics, physics and chemistry for two years in the PCSI–PC preparatory programme at Lycée Leconte de Lisle.

I'm drawn to analysis and abstract algebra. What I enjoy most about proofs is seeing how a general theorem can answer a very specific question.

## How can smooth waves add up to a jump?

One of my favourite examples comes from Fourier analysis. Take the first $N$ odd harmonics of a square wave.

$$
S_N(x) = \frac{4}{\pi}\sum_{k=0}^{N-1}\frac{\sin((2k+1)x)}{2k+1}.
$$

Every partial sum is continuous. Yet on $(-\pi,\pi)$ the pointwise limit is $-1$ to the left of zero, $1$ to the right, and $0$ at zero itself.

That jump tells us something about convergence. A uniform limit of continuous functions would be continuous, so the convergence here cannot be uniform.

I'd like to use Python to explore what happens near the jump. As we add more harmonics, does the first peak get lower, move closer to zero, or both?
