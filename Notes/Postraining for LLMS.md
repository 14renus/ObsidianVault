# SFT


# RL
goal: sharpen to modes of the distribution
- Tends to **sharpen** the distribution (collapsing onto high-reward modes unless regulated by a KL penalty)

Scalar reward score $R(x, y_i)$ for each sample

Samples are ranked/normalized against each other to push probability mass toward the highest-scoring ones

why: discrete tokens block backpropagation