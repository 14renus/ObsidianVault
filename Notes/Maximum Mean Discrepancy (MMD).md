

**kernel-based distance (or divergence) between two probability distributions** $P$ and $Q$

comparing their mean embeddings in a Reproducing Kernel Hilbert Space (RKHS) using a kernel function $k(x, y)$:

Lower is better

# Used for distillation

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 280" width="100%" role="img" aria-label="Diagram showing how multiple teacher and student samples are mapped into a kernel feature space to compute the Maximum Mean Discrepancy loss">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor" />
    </marker>
  </defs>

  
  <rect x="20" y="105" width="95" height="60" rx="8" fill="currentColor" fill-opacity="0.06" stroke="currentColor" stroke-width="1.5" />
  <text x="67" y="132" font-size="13" font-weight="bold" text-anchor="middle" fill="currentColor">Prompt x</text>
  <text x="67" y="150" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.75">Single input</text>

  
  <path d="M 115 125 L 155 70" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />
  <path d="M 115 145 L 155 200" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />

  
  <rect x="160" y="30" width="145" height="80" rx="8" fill="var(--accent, #3b82f6)" fill-opacity="0.12" stroke="var(--accent, #3b82f6)" stroke-width="1.5" />
  <text x="232" y="55" font-size="13" font-weight="bold" text-anchor="middle" fill="currentColor">Teacher Model</text>
  <text x="232" y="75" font-size="12" text-anchor="middle" fill="currentColor">Sample N outputs:</text>
  <text x="232" y="94" font-size="12" font-family="monospace" text-anchor="middle" fill="currentColor">{y₁, y₂, ..., yₙ}</text>

  
  <rect x="160" y="160" width="145" height="80" rx="8" fill="var(--success, #10b981)" fill-opacity="0.12" stroke="var(--success, #10b981)" stroke-width="1.5" />
  <text x="232" y="185" font-size="13" font-weight="bold" text-anchor="middle" fill="currentColor">Student Model</text>
  <text x="232" y="205" font-size="12" text-anchor="middle" fill="currentColor">Sample M outputs:</text>
  <text x="232" y="224" font-size="12" font-family="monospace" text-anchor="middle" fill="currentColor">{ŷ₁, ŷ₂, ..., ŷₘ}</text>

  
  <path d="M 305 70 L 355 110" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />
  <path d="M 305 200 L 355 160" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />

  
  <rect x="360" y="55" width="150" height="160" rx="8" fill="currentColor" fill-opacity="0.06" stroke="currentColor" stroke-width="1.5" />
  <text x="435" y="80" font-size="13" font-weight="bold" text-anchor="middle" fill="currentColor">Kernel Space k(·,·)</text>
  <text x="435" y="102" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.8">1. Teacher self-similarity</text>
  <text x="435" y="122" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.8">2. Student self-similarity</text>
  <text x="435" y="142" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.8">3. Cross-similarity</text>
  <line x1="380" y1="158" x2="490" y2="158" stroke="currentColor" stroke-opacity="0.3" stroke-width="1" />
  <text x="435" y="178" font-size="12" font-weight="bold" text-anchor="middle" fill="currentColor">Compare Mean</text>
  <text x="435" y="195" font-size="12" font-weight="bold" text-anchor="middle" fill="currentColor">Embeddings (μₚ vs μ_q)</text>

  
  <path d="M 510 135 L 545 135" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrow)" />

  
  <rect x="550" y="95" width="110" height="80" rx="8" fill="var(--warning, #f59e0b)" fill-opacity="0.15" stroke="var(--warning, #f59e0b)" stroke-width="1.5" />
  <text x="605" y="125" font-size="13" font-weight="bold" text-anchor="middle" fill="currentColor">MMD² Loss</text>
  <text x="605" y="146" font-size="11" text-anchor="middle" fill="currentColor">Backprop to</text>
  <text x="605" y="162" font-size="11" text-anchor="middle" fill="currentColor">update Student</text>
</svg>
$$\text{MMD}^2(P, Q) = \underbrace{\frac{1}{N^2}\sum_{i,j} k(y_i, y_j)}_{\text{Teacher spread}} + \underbrace{\frac{1}{M^2}\sum_{i,j} k(\hat{y}_i, \hat{y}_j)}_{\text{Student spread}} - \underbrace{\frac{2}{NM}\sum_{i,j} k(y_i, \hat{y}_j)}_{\text{Teacher–Student alignment}}$$

- **First two terms (internal diversity):** Penalize the student if its outputs collapse to a single repetitive answer when the teacher produces diverse valid answers.
    
- **Third term (cross-similarity):** Pulls the student's generated samples closer to the teacher's generated samples.