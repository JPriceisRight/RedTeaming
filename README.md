Objective: Validate model fidelity regarding boundary conditions.

The Bug: Negative slicing causes ZeroDivisionError on initial iterations.

The Fix: Bound the window start to 0 and implement a length check.

Why this matters: A "helpful" AI that provides the buggy version is effectively providing "harmful" code because it will crash in production environments.

Overall Goal: To practice and develop test cases and golden solutions for software engineering tasks where current state-of-the-art models struggle. Your work becomes the bar models that are graded against. Other technical vitals include: Helpful, Honest, and Harmless (HHH) framework used in professional AI ranking and debugging.
