
**Moravec's Law** is a principle in artificial intelligence and robotics which states a counter-intuitive idea:

> **"It is comparatively easy to make computers exhibit adult-level performance on intelligence tests or playing checkers, and difficult or impossible to give them the skills of a one-year-old when it comes to perception and mobility."**

In simpler terms: **The hard problems are easy, and the easy problems are hard.**

What we consider "high-level" or abstract reasoning (like calculus, chess, or logical deduction) requires little computation, while what we consider "low-level" sensorimotor skills (like walking, grasping, or recognizing a face) requires enormous computational resources.

---

### The Reasoning Behind the Law

The law was formulated in the 1980s by Hans Moravec, Rodney Brooks, and Marvin Minsky, who were pioneers in AI and robotics. The explanation lies in evolution:

1.  **The Billion-Year Head Start:** Our basic sensory and motor skills are the result of billions of years of evolution. The processes for seeing, walking, grasping objects, and understanding the physical world have been optimized, refined, and encoded in our DNA over an immense timescale.
2.  **Abstract Thought is New:** In contrast, abstract, logical thought is a very recent development, evolutionarily speaking. It has only been a key trait for a few hundred thousand years. Because it's new, it is a much less optimized and more fragile process, sitting on top of a massive, stable foundation of subconscious sensorimotor intelligence.
3.  **We're Unconscious of the Hard Work:** We are not consciously aware of the immense computational power our brains dedicate to processing sights, sounds, and coordinating muscles. It feels effortless. Because we are conscious of our abstract thoughts (like doing math), we mistakenly assume that *that* is the difficult part of intelligence.

As Moravec himself put it:

> "It is comparatively easy to make computers exhibit adult-level performance on intelligence tests or playing checkers, and difficult or impossible to give them the skills of a one-year-old when it comes to perception and mobility."

---

### Illustrative Examples

| Easy for Computers (Hard for Humans) | Hard for Computers (Easy for Humans) |
| :--- | :--- |
| Solving complex calculus problems | Walking across a cluttered room without falling |
| Playing chess at a grandmaster level | Picking up a wine glass without breaking it |
| Storing and recalling vast amounts of data | Understanding a sarcastic tone of voice |
| Proving logical theorems | Recognizing a friend's face in a crowd |
| Integrating large databases | Catching a ball |

### The Inverse Relationship

This relationship can be visualized as a graph showing the difficulty of reverse-engineering a human ability for a computer versus the time that ability has been evolving in animals:



As the graph shows, **older skills (like perception and movement) are far more difficult to replicate in machines than newer skills (like abstract reasoning).**

---

### Implications and Impact

Moravec's Law has had a profound impact on the field of AI and robotics:

1.  **Explained Early AI's Failures:** In the early days of AI (1960s-70s), researchers predicted human-level AI was just a decade away. They focused on "high-level" tasks like chess and theorem-proving and made quick progress. However, they consistently failed to build robots that could navigate a simple room. Moravec's Law explained why: they were trying to build the penthouse before laying the foundation.
2.  **Shift to "Bottom-Up" AI:** This law, along with the work of Rodney Brooks, led to a paradigm shift. Instead of trying to build a central, logical "brain," researchers began focusing on building robust, reactive systems for perception and movement first—a more biologically-inspired, "bottom-up" approach.
3.  **The Rise of Modern Robotics and Machine Learning:** The immense difficulty of perception is precisely why modern AI relies so heavily on machine learning, especially deep learning. These techniques are well-suited for finding patterns in the noisy, high-dimensional data from sensors (like cameras and microphones), which is the kind of problem our ancient visual and auditory cortices solve.

### Is the Law Still Relevant Today?

**Yes, absolutely.** While we have made staggering progress in specific areas (e.g., computer vision with self-driving cars, motor control with Boston Dynamics robots), the fundamental challenge remains.

A state-of-the-art robot can perform backflips but may still struggle to open an unfamiliar door. An AI can diagnose diseases from medical images but can be utterly fooled by a simple adversarial sticker. The "easy" problems of common-sense reasoning and general-purpose physical interaction in an unstructured world remain the grand challenges of AI, just as Moravec's Law predicted.
