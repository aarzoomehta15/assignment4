# Learning Probability Density Function using GAN

## Transformation Parameters

University Roll Number: 102303061

The transformation used in the assignment is:

z = x + a_r sin(b_r * x)

where:

a_r = 0.5 (r mod 7)  
b_r = 0.3 (r mod 5 + 1)

For r = 102303061:

a_r = 0.0  
b_r = 0.6  

Since a_r = 0, the transformation simplifies to:

z = x

Thus, the transformed variable z is the same as the original NO2 concentration values.

---

## GAN Architecture

A simple Generative Adversarial Network (GAN) was implemented using PyTorch.

Generator:
- Input: Random noise sampled from N(0,1)
- Layer 1: Linear (1 → 16) + ReLU
- Layer 2: Linear (16 → 16) + ReLU
- Layer 3: Linear (16 → 1)
- Output: Generated samples (z_f)

Discriminator:
- Input: Sample value (real z or generated z_f)
- Layer 1: Linear (1 → 16) + ReLU
- Layer 2: Linear (16 → 16) + ReLU
- Layer 3: Linear (16 → 1) + Sigmoid
- Output: Probability of sample being real

The discriminator learns to distinguish real samples from generated samples, while the generator learns to produce samples that resemble the real distribution.

---

## PDF Estimation

After training the GAN, 10,000 samples were generated from the trained generator.  
Kernel Density Estimation (KDE) was then applied to these samples to approximate the probability density function of the transformed variable z.

The resulting plot represents the estimated PDF learned by the GAN.

---

## Observations

Mode Coverage  
The generated distribution shows a strong peak around lower values of z. This indicates that the GAN successfully captured the dominant region of the NO2 concentration data.

Training Stability  
During training, both generator and discriminator losses remained relatively stable across epochs, indicating stable GAN training without divergence.

Quality of Generated Distribution  
The estimated PDF produced from generated samples resembles the expected shape of the NO2 distribution, which is right-skewed with higher density at smaller concentration values.
